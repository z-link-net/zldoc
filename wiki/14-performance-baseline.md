# 14 性能基准与解读原则

> **文档状态：CURRENT（2026-12-11 源码核查；性能数据仍以 2026-10 的权威轮次为准）**
> 生态里流传的 QPS 数字很多，但**只有一份是权威记录**，且它自带"哪些数不能信"的规则。
> 本页写：权威源在哪、一次基准必须留下什么证据、判定逻辑的代码落位、以及**当前门禁阈值**。
> 跨后端的能力/选型对比见 [07b](07b-backend-selection.md)；发压引擎本身见 [12](12-zlbench-verification.md)。

## 1. 唯一权威基准源

> ⚠️ 2026-12-31 核查：`zlstack/docs/dual-host-benchmark.md` 在当前 zlstack 工作树缺失（仅 git 历史可检索）。
> 现存摘要见 [zlstack/docs/wiki/12-performance.md](../../zlstack/docs/wiki/12-performance.md)；历史数字引用需带日期，
> 新结论应恢复该文档或重新跑同口径基准。

原权威源：`zlstack/docs/dual-host-benchmark.md`（**1,456 行 / 25 个二级标题**），
标题下第一句就定死了它的定位：

```text
本文档定义了 zlstack 的标准双机压测流程与记录口径，旨在消除单机回环路径导致的性能失真。
```

```bash
grep -c '^## ' zlstack/docs/dual-host-benchmark.md   # → 25
wc -l zlstack/docs/dual-host-benchmark.md            # → 1456
```

> ⚠️ **章节编号有重复**：`## 10` 出现两次（L241「zlwebserver 空闲 CPU 优化」与 L272「2026-09-05 阶梯压测」）。
> 引用形如"§10"时必须带日期或标题，否则歧义。全文**只有一个章节标了 `CURRENT`**（§21，L1064），
> 登记于 [16](16-known-limitations.md) §5。

**其余性能文档的正确读法**（状态标记是文档自带的，不是我加的）：

| 文档 | 自带状态 | 该怎么用 |
|------|----------|----------|
| `zlstack/docs/dual-host-benchmark.md` | 无标记，但§21 标 `CURRENT` | **权威数值源** |
| `zlstack/docs/RUNBOOK_PERF_TUNING.md` | `RUNBOOK (2026-10-02)` | 环境调优规程（零代码/低代码），含"451 RPS → 1.75 万 QPS"的成因 |
| `zlstack/docs/48H_STABILITY_SOAK_PLAN.md` | `TARGET` | 长稳**验收目标**，第八节才是当前实现边界（§7 本页展开）；**2026-12-31 核查该文件当前工作树缺失** |
| `docs/pressure_testing_methodology.md` | **`HISTORICAL (2026-06)`** | 只读史；文中引用的 `zlstack/scratch/run_pressure_levels.py`、`manual_bench.sh`、`run_all_bench.sh` **目录已不存在**（`ls zlstack/scratch` → No such file）。新数据一律不从这里取 |

## 2. Append-Only 记录规范（为什么数据可以"很差"但不能被覆盖）

§20 原文（L697–700）：

> **测试数据记录原则（Append-Only 规范）**：
> 权威基准测试遵循**追加模式（Append-Only）**记录，严禁覆盖历史轮次数据。通过保留历次测试环境、
> 发压机规模与拓扑差异，实现多阶段性能演进的可追溯比对，直观识别性能退化、研判退化根因并闭环验证修复成果。

这条规范的直接后果，也是读这份文档最容易踩的坑：**同一份文档里的数字来自不同拓扑、不同工具、不同优化阶段，
不可同表混读**。例如 §20 用 `net_af_packet` vdev 测 DPDK，§23 用原生 `net_ixgbe` PMD 重测（[07b](07b-backend-selection.md) §6.2 已明确两者不可互比）。

§4 规定每次正式压测**至少**记录 9 个字段：

| 字段 | 说明 |
|------|------|
| UTC 时间 / Mode / Command | Mode 取 `native` / `af_xdp` / `af_xdp+xdp_redirect` |
| Requests/sec / P99 Latency / Errors | Errors 必须按 connect/read/write/timeout **分桶** |
| XDP Stats | `delta_hit`、`delta_redirect` |
| Note | 瓶颈分析与优化版本说明 |

## 3. 结果必须可归因于具体 binary（provenance 是代码，不是习惯）

[scripts/lib/benchmark_gate_lib.sh](../../zlstack/scripts/lib/benchmark_gate_lib.sh) L38–52 的 `write_build_provenance`
在每个 gate 的 metadata 文件里写四行（注释标号 `P0-A §11.4`）：

```bash
commit=$(git -C "$root_dir" rev-parse HEAD ...)          # commit=
binary=$(sha256sum .../zig-out/bin/zlstackd ...)          # binary_sha256=
cfg_digest=$(sha256sum "$root_dir/zlstack.toml" ...)      # config_digest=
backend_mode=$(grep -E '^\s*backend\s*=' zlstack.toml)    # backend_effective_mode=
```

即「**这个数字对应哪个 commit、哪个二进制、哪份配置、哪个后端档位**」四件事同时可查。
`write_gate_metadata` 另附 `mode/started_at_epoch/started_at_utc/hosts/pid/cwd`。

配套的两条新鲜度纪律同样在代码里：

- `verify_fresh_file`（L188–202）：产物必须 `mtime >= RUN_STARTED_AT - grace`（默认 2s），否则 `stale_runtime_sample`。
  注释解释了**为什么用 `stat -L`**：`/tmp/zlstackd.log` 常是到 `/var/log/zlstackd.err` 的符号链接，
  `stat` 默认取链接本身的 mtime（创建时刻），会把新鲜样本误判为 stale。
- `verify_artifact_set_fresh` / `wait_for_real_af_xdp_files`（最长 90s 轮询）：整组工件齐备才算数。

## 4. 解读原则：五条（前三条是文档 §5 原文）

1. **错误主导区间不作为性能结论**：`timeout` 或 `connect errors` 占比超过 **5%**，该区间吞吐量作废。
2. **必须与 `native` 横向对比**：所有 AF_XDP 数据要与原版内核协议栈结果对照。
   → 据此核查，**§24（多语言压测）没有 native 对照组**，其中「Python 相比内核栈获得 3~5 倍性能跃升」
   属于**未在本轮实测的推断**（复现命令里只有 `wrk → SUT`，无内核栈基线表）。登记于 [16](16-known-limitations.md) §5。
3. **有效性证据必须自证走了零拷贝路径**：必须附带 `XDP_TOTAL` 统计，证明流量确实命中 XDP 零拷贝路径
   （而非悄悄回落内核）。
4. **发压端饱和 = 上限尚未测到**（§19 与 §21 的数据表都留了 `SUT 资源状态` 列正是为此）。
   判定能力在 zlbench 侧实现：`stats/saturation.zig`（发压端自身饱和判定）+ `stats/environ.zig`（环境快照随报告落盘），
   见 [12](12-zlbench-verification.md) §4。反例教训在 §19：单 App 在 20k 档 `App CPU 100%（单核饱和）`，
   此时 42,301 QPS 是**单核算力上限**，不是协议栈上限。
5. **候选瓶颈不得称主瓶颈**：SOAK 方案第八节结尾的原文是本生态最严格的一条自我约束——

   > 上述 P2 是当前代码支持的候选成本来源，**尚未测得占比，不能称为已确认的主瓶颈**。
   > 停止条件：正确性回归、错误率上升、P99 恶化、守恒破坏，任一出现即撤回该优化实验。
   > 性能记录仍以 `dual-host-benchmark.md` 为准，**不用本次静态审查覆盖历史实测**。

## 5. 判定逻辑的代码落位：28 个 fail-closed 校验函数

`benchmark_gate_lib.sh` 共 **380 行 / 28 个函数**，文件头一句话是整套门禁的宪法：

```bash
# Functions only inspect caller-provided files or values; they never create a
# synthetic performance result.
```

**绝不合成结果**——所有函数只检查调用方给的文件/值。三类守恒判据最能体现取态：

### 5.1 TX 描述符守恒（`verify_xdp_diag_line`，L110–121）

```bash
# 13 个必填字段缺一不可，且
rx_drop == rx_invalid == tx_invalid_kern == rx_ring_full == fill_empty == 0   # 任何丢弃即失败
tx_alloc  ==  tx_submit                    # 发布必须全部提交（不静默丢预留）
cq_completion <= tx_submit                 # 完成数不得跑到提交前面
tx_region_used == tx_submit - cq_completion  # 在途量必须严格等于差额
```

`verify_af_xdp_diag_file` 按队列逐个取**最新一条** `XDP_DIAG|q=N|`（多 IO worker 会交错打印），
队列数默认 `ZLSTACK_AF_XDP_QUEUE_COUNT=4`，少一个队列的记录就 `missing_xdp_diag_q{N}`。
`verify_af_xdp_quiescent` 是压测收尾版本：要求 `cq_completion == tx_submit` **且** `tx_region_used == 0`
——即"系统真的排干了"，而不是快照恰好取在排空前。

### 5.2 连接生命周期守恒（`verify_conn_lifecycle_line`，L226–241）

```bash
destroy <= alloc ; established <= alloc ; close <= established ; destroy <= close
live             == alloc - destroy
close_pending_gc == close - destroy
# 本检查在负载静默后运行，因此任何 live/pending 都是泄漏，不是瞬时观测值
live == 0 && close_pending_gc == 0
```

这就是 §19 那句「`alloc == established == close == destroy`，无任何资源泄漏」的**可执行形式**。

### 5.3 数字自身的可信度

| 函数 | 判据 | 拦的是什么 |
|------|------|-----------|
| `verify_result_accounting` | `errors <= requests` 且 `abs(error_rate − errors*100/requests) <= 0.05` | 报告里的错误率与错误计数**自相矛盾**（说明解析取错了字段） |
| `verify_qps_sample` | QPS/P99/错误率/请求数**必须都是合法数值**，再做 `qps>=min && p99<=maxp && err<=maxe` | 缺字段填 0 蒙混过关；注释直接判 `zero_or_invalid_requests` |
| `verify_sample_set` / `median_numeric_samples` | 样本数 ≥ 要求且全为非负数；**取中位数**而非均值 | 单档一次采样的噪声被当成结论 |
| `parse_key_value_record` | 键名正则、值必须纯数字、**重复键即失败**、必填字段缺失即失败 | 格式漂移导致的静默错读 |
| `verify_multi_app_identity` | 存活 PID ≥ 期望数，且 `pid=` 与 `runtime_slot=` **去重后各自 ≥ 期望数**；优先读 `/var/run/zlstack/app-runtime` 快照 | 「4 个 App 其实注册成同一个 slot」→ 横向扩展数据全是假的。注释明写「**never infer identity from PIDs alone**」 |
| `verify_listener_restart_file` | 监听器重启计数守恒 | accept 失败被记成"正常" |
| `verify_long_stable_config` | `duration == period * samples` **且** `samples >= 3` | 长稳参数拼不拢（声称跑了 48h 其实只覆盖 6h） |

> 这与 [13](13-build-test-gates.md) §5.3 是同一种工程审美：**先证明测量本身可信，再谈数字大小。**

## 6. 三条门禁的实测阈值（可复现）

| 门禁脚本 | 入口 | 阈值（代码默认值） |
|----------|------|--------------------|
| **连接容量分级** `benchmark_conn_capacity.sh`（634 行） | 场景 A/B/C × 梯度 `10k/20k/50k/75k/100k/131k` | A 纯空闲：建立成功率 **≥95%**、每连接 RSS **≤512KB**、空闲定时器 CPU 增量 ≤3%（**仅记录不判 FAIL**，忙轮询 daemon baseline ~30% 噪声大）、回收后 **0 泄漏**；B 低频心跳：P99 **≤3000ms**、错误率 **≤1%**、心跳请求非零；C 饱和全流量：聚合 QPS **≥8000**、错误率 **≤1%**、P99 **≤3000ms** |
| **固定速率** `test_rate_1000.sh`（177 行） | `RATE=1000`，`--duration 10`，远端 wrk2 | `MIN_QPS=500`、`MAX_P99=50`（ms）、`MAX_TIMEOUTS=35`、socket errors(connect/read/write) **严格为 0**、压测前后 `zlstackd`/`zlwebserver` **PID 必须一致**（崩溃/重启即失败） |
| **多 App 聚合** `benchmark_multi_app.sh`（484 行） | `BENCHMARK_*` 全套可覆盖 | `MIN_TOTAL_QPS=10000`、`MIN_HOST_QPS=5000`、`MAX_P99_MS=500`、`MAX_ERROR_RATE=1`（%）、`MIN_TOTAL_CONCURRENCY=5000`、`SAMPLES=3`、`RATES=5500`；远端 `ulimit -n 262144`；失败判定分四类落名：`FAIL(accounting)` / `FAIL(sample_gate)` / `FAIL(runtime_accounting)` / `FAIL(tx_quiescence)` |

**两处需要点名的阈值不一致**（都是文档/代码对不上，以代码为准）：

1. `test_rate_1000.sh` 头部注释声明「QPS **>= 850**」「Timeouts **<= 15**」「P99 <= 50ms」，
   而代码实际是 `MIN_QPS=500` / `MAX_TIMEOUTS=35`。注释还补了一句归因（L150）：
   「根据发生器 wrk2 单机吞吐校准，短测下限 500 QPS」——**头部注释未同步**。
2. 同脚本 P99 判定写成 `bc -l 2>/dev/null || echo 0`：若 wrk 输出里没有可解析的 P99，
   表达式退化为 `0` → 断言**不触发** → 该项静默通过。
   这正是 §5 `verify_qps_sample` 存在的理由（它对 `p99 > 0` 做硬性非空校验），
   而 `test_rate_1000.sh` 没有改用 gate_lib。**登记于 [16](16-known-limitations.md) §5。**

拓扑变量全部走 `scripts/benchmark.env`（`SUT_IP`/`SUT_PORT`/`SUT_IFACE`/`GEN1_IP`/`MGMT_IP`…），
仓库只提交 `benchmark.env.example`，运行时实例已被 `.gitignore` L27 排除（`git check-ignore -v` 验证）——
这与 [13](13-build-test-gates.md) §5.2 阶段 11「硬编码内网字面量必须可 env 覆盖」的门禁一致。

## 7. 长稳：目标与实现的二分必须一起读

`48H_STABILITY_SOAK_PLAN.md` 的状态是 **`TARGET`**，其第八节（L196+）标题为
「2026-10-31 代码审计与修复方案」，把内容切成两张表：

**CURRENT（已落实的执行器修复，8 项）** —— 这一节读起来像 bug 单，但**每一条都是"假 PASS 的成因"**：

| 问题 | 原始代码证据 | 影响 |
|------|--------------|------|
| 缺样误判 PASS | SSH 全部带 `\|\| true`，awk 对缺失字段填零 | 非零退出/坏结构/零成功请求现在都失败 |
| CLI 格式漂移 | 文本输出是 `Live (alloc-destroy)`，脚本搜 `live=` **恒取不到** | 改为严格解析 JSON 信封；最多等 30s，缺失**不作零** |
| 后台参数丢失 | `bash -c` 访问未 export 的变量，子进程回落到默认值 | 位置参数传递 + 独占 flock + 失败停止调度 |
| 周期漂移 | 13×30s 负载却只预留 255s，**48 轮多算 108 分钟** | 用实际 elapsed 计算余量，超时失败，不重叠发压 |
| 崩溃被掩盖 | 每轮重新启动缺失服务；只取 `pgrep` 第一项 | 仅初始启动；9 进程 PID+starttime 基线，缺失/歧义/重启即失败 |
| 清理范围过大 | 全局 `pkill` | 仅停止本次启动且 starttime 匹配的应用 |
| 裁决不完整 | WARN 不影响退出，心跳失败仅打印 | cycle/worker 输出 `gate_result`，失败非零退出 |
| 报告开销无界 | 每轮 13 个 HTML 导出没有超时 | 单项 15s 上限；**HTML 非裁决证据，原始 JSON 和退出码为准** |

**TARGET（仍未达成的验收，5 条）**：不是 48 小时持续满负载（是每小时 13 项串行 + 间歇心跳）；
drop/ring/metrics 仅采快照并检查命令可用性，**尚未实现硬件丢包差值与 TX/CQ/SHM 守恒裁决**——
「不能将 cycle PASS 解读为这些目标已通过」；`kill -9` 测试尚未证明被杀进程**持有过真实连接与 SHM 借出资源**；
只用一个 `LOADGEN_IP`，**不是双机 6-IP 容量基准**；TLS 协商版本、H3 路径证明、`XDP_TOTAL` 仍缺原始证据；
Prometheus 是每轮快照而非连续时序。

第七节红线表（目标值，非实测）：9 大基石服务 PID 48h 严格不变、`live == 0`（>0 持续 30s 判 FAIL）、
`zlstackd` RSS 累计增长 `<10%`、FD 差值 `<=5`、空闲 50 分钟后首包 RTT `<5ms`、错误率 `<0.05%`。

执行器 `scripts/soak/soak_48h_runner.sh`（**684 行**）确实存在，用法即第八节给的三条：

```bash
SOAK_OUTPUT_DIR=/tmp/zlstack-soak-trial ./scripts/soak/soak_48h_runner.sh run-single-cycle --short   # --short 每项 5 秒，不等价 48 小时通过
SOAK_OUTPUT_DIR=/tmp/zlstack-soak-full ./scripts/soak/soak_48h_runner.sh start --hours 48 --interval 3600
SOAK_OUTPUT_DIR=/tmp/zlstack-soak-full ./scripts/soak/soak_48h_runner.sh stop                          # 不停止非本次启动的外部应用
```

## 8. 当前权威数据快照（引用时必须带轮次）

| 轮次 | 日期 | 口径 | 代表数据 |
|------|------|------|----------|
| §19 | 2026-09-30 | 6 源 IP 分布式 → SUT:8080，15s/档，HTTP/1.1 | 单 App 峰值 **42,301.98 QPS @20k**（App 单核 100%）；4 App（绑核 8–15）**72,794.64 QPS @20k，+72.1%，0 错误**；50k 档 19,540.68 QPS、92 错误、生命周期守恒 |
| §21（唯一 `CURRENT` 标记） | 2026-10-23 | Round 6：客户端 `fillStreams` 三态 + 服务端 flow affinity 修复 | 单 App 双客户端隔离 **135.70 → 19,135.13 QPS（141x）**；zlbench `-s 100` 单连接流数 **73 → 14,445 QPS（198x）**；6-IP H3 历史口径 13,798 → 峰值 17,070（**+6%**）；「每次跑必现 1 个 IP 塌陷」现象消除（最低 1,222） |
| §20 / §23 | 2026-10-20 / 10-28 | **不同 DPDK 形态**：af_packet vdev vs 原生 ixgbe PMD | 见 [07b](07b-backend-selection.md) §6（含三处根因）；**两表不可混读** |
| §24 | 2026-10-28 | DPDK 原生 PMD，5 语言 echo_server，官方 `wrk`，15s/4 线程 | 300 并发档：**Rust 41,928.75 / Go 32,141.93 / C 14,818.66 / Python 6,653.17 / Node.js 5,170.52 QPS**；100 并发档 Rust 30,915.75（P50 2.45ms，P99 17.37ms）。⚠️ 无 native 对照组（§4 原则 2） |
| §22 | 2026-10-24 | **缺陷登记**（zlbench H1 收链竞态 ZB-6 + 引擎同步缺口） | 明文「**不改动性能口径**」——这类章节只登记问题，其数据不进结论 |

> 三句话读懂这份快照：**(a)** 单 App 的天花板是 CPU 单核，不是协议栈（§19）；
> **(b)** 横向扩展的前置条件是 **per-shard 无锁 accept 队列 + 进程绑核**，缺一个就回退（§19 归因于 commit `ace6158`）；
> **(c)** 一次哈希位宽修复能带来 141 倍差距（§21）——**说明"性能问题"经常其实是"正确性问题"**，
> 这正是 §5 那批守恒门禁存在的意义。

> **2026-12 的性能相关改动尚无同口径复测**：DPDK 批量回收、UDP GRO/GSO、io_uring 跨 fd 批量发送、
> HTTP/1.1 pipelining、`sendfile` 静态文件、QUIC PMTU/迁移校验等已合入，但**没有新增双机权威基准轮次**。
> 在补齐 §2 的 Append-Only 记录前，不得把这些代码改动写成“性能提升”；上表数据仍只对应各自的
> binary/提交与轮次。

## 9. 复现入口

```bash
cd zlstack
./scripts/zlstack.sh list --check                       # 脚本索引与 README 是否一致（ci_gate 阶段 8）
SUT_IP=... GEN1_IP=... source scripts/benchmark.env     # 或直接 cp benchmark.env.example benchmark.env
./scripts/joint_debug/http_probe.sh <SUT_IP> 18080 / /tmp/probe.out    # 冒烟：HTTP/1.1 200 且 curl 退出码 0
./scripts/bench/http/run_stepped_bench.sh 18080 30 "5000,10000,20000,30000,50000" 10 http
./scripts/bench/http/run_6ip_multi_bench.sh 18080                  # 6 IP × 4 端口多流
./scripts/bench/http/benchmark_conn_capacity.sh --scenario c --gradients 10000,20000
./scripts/gate/test_rate_1000.sh --dry-run                   # 离线自检；去掉 --dry-run 才真发压
./scripts/bench/http/benchmark_multi_app.sh                        # 2 App 聚合门禁（BENCHMARK_* 可调）
```

`scripts/` 当前 **94 个 `.sh`/`.py`**，其中 `run_6ip_*.sh` 系列 10 个（H1/H2/H3/H3-stepped/H3-ladder.py/QUIC/UDP/balanced/single-port/multi）。
`run_stepped_bench.sh` 的默认梯度就是 `STEPPED_GRADIENTS=5000,10000,20000,30000,50000`，
15s/档、冷却 5s、`BENCH_THREADS=4`，且**优先读 `benchmark.env`**。

## 相关页面

- [07b-AF_XDP 与 DPDK 后端对比与选型](07b-backend-selection.md)（本页引用的 §20/§23/§24 是权威基准文档的章节号，该页给的是机制解释与三处根因）
- [12-压测与验证体系：zlbench](12-zlbench-verification.md)（分位数、发压端饱和、SLA 三元组、T0 屏障）
- [13-构建系统与测试门禁](13-build-test-gates.md) §5.2（阶段 5/8/9/11 与基准门禁的挂接关系）
- [05-数据面：共享内存环与零拷贝](05-shared-memory-dataplane.md)（§5.1 那些守恒等式对应的真实数据结构）
- [06-端到端调用时序](06-end-to-end-flows.md) §6（`CONN_LIFECYCLE` 的状态机来源）
- [15-运维 Runbook 与脚本入口](15-operations-runbook.md)（调优规程的命令行落位）
- [16-生态级已知限制与负面清单](16-known-limitations.md) §5（基准口径缺陷）
- [19-术语表与量化口径](19-glossary.md)（QPS/P99/error rate 的统计定义）

## 编写依据

- 权威源与规范：`zlstack/docs/dual-host-benchmark.md` L1–68（§1 目标环境/§2 工具/§3 流程/§4 记录规范/§5 解读原则）、
  L697–700（Append-Only 原文）、L646–684（§19）、L1064–1130（§21 CURRENT）、L1221–1283（§22）、L1367–1456（§24）；
  `grep -c '^## '` → 25、`grep -oE '^## [0-9]+' | sort | uniq -d` → `## 10`、`wc -l` → 1456。
- 判定代码：`zlstack/scripts/lib/benchmark_gate_lib.sh` L1–52（不合成结果 + provenance）、L55–109（样本集/键值解析）、
  L110–157（XDP 守恒与静默态）、L188–225（新鲜度与符号链接注释）、L226–250（生命周期守恒）、
  L295–380（QPS/账目/多 App 身份/长稳配置）；函数计数 `grep -c '^[a-z_0-9]*() {'` → 28。
- 阈值：`zlstack/scripts/gate/test_rate_1000.sh` L1–16（头部声明）与 L137–167（实际断言）；
  `zlstack/scripts/bench/http/benchmark_multi_app.sh` L14–43、L105、L371–436；
  `zlstack/scripts/bench/http/benchmark_conn_capacity.sh` 634 行 + `dual-host-benchmark.md` §6（A/B/C 表）。
- 长稳：`zlstack/docs/48H_STABILITY_SOAK_PLAN.md` L1–2（`TARGET` 声明）、L151–165（红线表）、L196–241（第八节 CURRENT/TARGET 二分）；
  `zlstack/scripts/soak/soak_48h_runner.sh`（684 行）。
- 历史与调优：`docs/pressure_testing_methodology.md` L3–4（`HISTORICAL` + 指向权威源）、`ls zlstack/scratch` → 不存在；
  `zlstack/docs/RUNBOOK_PERF_TUNING.md` L1–20（RUNBOOK 状态、硬件基准、451→1.75 万成因）。
- 规模与配置：`ls zlstack/scripts/*.sh *.py | wc -l` → 70；`scripts/benchmark.env` 与 `.example`、
  `.gitignore` L27 + `git check-ignore -v`；`run_stepped_bench.sh` L28–36（默认梯度）。
