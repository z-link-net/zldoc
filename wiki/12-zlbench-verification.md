# 12 压测与验证体系：zlbench

> **文档状态：CURRENT（2026-12-31 源码核查；含服务端采样/时序配对/产物索引与控制面安全恢复）**
> zlbench 是生态里唯一的**发压/门禁平台**，也是「跨仓验证」的执行者。
> 本页只写它与生态的关系：**为什么它必须跑在 posix 后端上、它如何被 zlstack 脚本分发、CI 如何吃它的 API**。
> 用法细节以 [zlbench 项目 Wiki](../../zlbench/docs/wiki/Home.md)（24 页）为准。

规模基线：`src/` **103 个 `.zig` / 32,130 行**（`find zlbench/src -name '*.zig' | xargs wc -l`），
`^test "` 静态声明 **201** 条，`.version = "0.5.0"`，**零 Zig 第三方依赖**（`build.zig.zon` 只有两条 `.path` 依赖）。

## 1. 依赖方向：一条刻意的"自断退路"

```zig
// zlbench/build.zig L172–177
// 依赖 zlcore (posix backend, 不需要 AF_XDP/zlstack 驱动，压机标准 Linux 协议栈)
const zlcore_dep = b.dependency("zlcore", .{
    .target = target, .optimize = optimize,
    .backend = @as(Backend, .posix),        // ← 硬编码，不是选项
});
```

这条 `.backend = .posix` 的**硬编码**是整个生态最重要的一条验证纪律：

- 压测机若也用 zlstack 后端，则「**用被测者测被测者**」——发压侧与被测侧共享同一份 UDS/SHM/UMEM 代码，
  任何数据面缺陷会同时出现在两端，性能差异失去意义，共因失效无法暴露。
- 因此 zlbench 的网络出口永远是**内核协议栈**，与 `192.168.2.148`（SUT，用户态）形成异构对照。
- 对照 [11](11-sdk-and-cli-toolchain.md) §1：zlstack-sdk 那边是 `.backend = .zlstack` 硬编码。
  **两个仓各自把后端选死，方向相反**——这是设计，不是巧合。

| 依赖 | 用法 | 生态风险 |
|------|------|----------|
| `zlcore`（posix） | TCP/UDP 收发与 epoll 驱动 | 无共享数据面，安全 |
| `zlquic`（默认 native 纯 Zig；hybrid 为可选 ngtcp2 路径） | HTTP/3 客户端 | ⚠️ 被测的 H3 服务端（zlwebserver）**经 zlcore 使用同一份 zlquic 实现**（[10](10-applications.md) §6）。同一份 H3 代码在两端 → **一处协议 bug 可能自我掩盖**。生态的补偿手段是引入第三方对照：`scripts/h3_interop_smoke.sh` + `h3_aioquic_server.py`（Python `aioquic` 服务器，README 口径明确标注它**需 Python 依赖、不入门禁**） |

## 2. 协议引擎面（全部自研，不链 wrk/h2load）

```text
src/engine/  http1.zig(+session/response)  http2.zig(+frames/flow/request/slots)
             http3.zig(+callbacks/parser/quic_setup/slots)  websocket.zig  grpc.zig
             conn_fsm.zig  csys.zig  worker.zig
src/proto/   hpack.zig  qpack.zig(+qpack_dyn)  protobuf.zig  websocket_frame.zig
             quic_client_tls.zig  address.zig  http_request.zig
```

| 能力 | 落位 | 跨仓意义 |
|------|------|----------|
| HTTP/1.1 连接池 + Pipeline | `http1.zig` / `http1/{session,response}.zig`（response 单文件 22 条测试，是全仓最高） | 对标 `wrk`；zlstack 侧 `run_6ip_multi_bench.sh` 用它 |
| HTTP/2 多路复用 | `http2.zig` + 自研 HPACK（动态表 + 霍夫曼） | 对标 `h2load`；§23 实测 48 万 QPS 的发压端 |
| HTTP/3 QUIC | `http3.zig` + 自研 QPACK + `quic_client_tls.zig`（TLS 1.3 握手） | 经 zlquic/ngtcp2；**实验性**，不纳入硬门禁（zlbench wiki [12 §1](../../zlbench/docs/wiki/12-known-limitations.md)） |
| WebSocket / gRPC | `websocket.zig` + `protobuf.zig`（5 字节 Envelope） | 覆盖 zlwebserver 之外的 SUT 类型 |
| 双栈地址解析 | `proto/address.zig`（支持 `[::1]` 语法） | 与 zlink 的 IPv6 面（[08](08-zlink-engine-integration.md) §7）呼应 |

`proto/http_request.zig` 的注释点明控制面读请求的两条规矩：**分片收齐** + **超上限显式返回 413**——
控制面（API）不静默截断，与 [11](11-sdk-and-cli-toolchain.md) §8.4 CLI 信封「半截 JSON 比没有 JSON 更坏」是同一条生态纪律的两次落地。

## 3. 场景模型（`src/scenarios/`）

| 场景 | 文件 | 语义 | 与生态门禁的关系 |
|------|------|------|------------------|
| blast | — | 高吞吐压测（对标 wrk 的基本面） | `zlbench_jobs.jsonl` 里可见 `"scenario":"blast"` |
| ladder | `ladder.zig` | 自动化并发阶梯扫描 + **加权 SLA 门禁** | `zlbench.toml [ladder].gradients = [5000,10000,20000,30000,50000]` |
| soak | `soak.zig` | 长稳 + 周期采样（默认 3600s / 60s 采样 / 10000 并发） | 内存环/租约泄漏类缺陷的唯一可靠捕获路径（[05](05-shared-memory-dataplane.md) §7） |
| baseline | `baseline.zig` | 基线捕获与**历史回归对比** | `[baseline] qps_regression_pct=5.0 / p99_regression_pct=20.0 / max_error_rate_pct=1.0` |
| adaptive | `adaptive.zig` | 动态**拐点探测 + 安全熔断** | CI 模板里 `"scenario":"adaptive"` 就是用它找容量拐点 |
| capacity | `capacity.zig` | C10k~C100k+ 连接容量分级验证 | 对齐 zlink 会话表容量口径（[08](08-zlink-engine-integration.md) §7：监听器也占 TCP 槽位） |
| chaos | `chaos.zig` | **RST 暴毙 / 空闲突发注入** | 验证 [06](06-end-to-end-flows.md) §6 的关闭状态机与 claimant 崩溃救援 |
| transaction | `transaction.zig` | 会话级多步上下文串联（**原型，Roadmap**） | 不入门禁，如实标注 |
| template | `template.zig` | 请求变量生成（UUID v4 / 时间戳 / 计数器） | 避免服务端缓存命中造成虚高 |

## 4. 度量层：分位数与"发压端自身是否饱和"

```text
src/stats/  ddsketch.zig   分位数估计（无界基数下的 P50/P90/P99）
            metrics.zig    指标聚合（17 条测试，全仓第二）
            saturation.zig 发压端自身饱和判定           ← 关键
            proc_sample.zig /proc 采样（CPU/内存/fd）
            environ.zig    运行环境快照                ← 数据可溯源
            time.zig      时钟口径
src/report/ csv | html | markdown | prometheus | timeseries | report
```

`saturation.zig` 与 `environ.zig` 是两个决定「数据能不能信」的模块：
前者回答「压测机自己是否已成瓶颈」，后者把环境快照随报告落盘。
`docs/dual-host-benchmark.md` 中「**单发压机时客户端 CPU 见顶**」这类结论（[07b](07b-backend-selection.md) §6.1 表格原注）
正是这类判定的产物——发压端饱和时，被测端的真实上限**尚未测到**。
判读规则的完整版见 [14-性能基准与解读原则](14-performance-baseline.md)。

## 5. 分布式发压：控制机-Agent 两层，T0 纳秒屏障

```text
src/orchestrator/  cluster.zig        节点发现、SSH 自动部署、6-IP 分布式发流
                   cluster_manager.zig  500+ 发压机 T0 纳秒屏障广播调度 + 指标流式聚合
                   remote_exec.zig    ssh/scp 引号唯一来源 + 远端失败诊断（stderr/exit 码回传）
src/agent/agent.zig  常驻 Agent：监听 9091，多任务槽并发（上限 16）
```

`zlbench.toml` 的拓扑表达即 07b §6 实测所用的那套：

```toml
[cluster]
bind_ip = "192.168.2.149"                    # 控制机走管理网卡
hosts   = ["192.168.2.31", "192.168.2.32"]   # GEN1 / GEN2
[[cluster.generators]] ip = "192.168.2.31"
vips = ["192.168.2.34", "192.168.2.35"]       # 每机 2 个 VIP → 6 IP 打流来源
[[cluster.generators]] ip = "192.168.2.32"
vips = ["192.168.2.36", "192.168.2.37"]
```

- **多 VIP 的意义不是"制造更多连接"，而是制造更多 RSS 哈希桶**：
  zlstack 侧靠 Toeplitz RSS 分流（[07b](07b-backend-selection.md) §2），单源 IP 会被哈希进同一队列，
  多 IP 才能真正压满多队列——`run_6ip_*_bench.sh` 的命名即来源于此。
- **T0 纳秒屏障**解决分布式发压的老问题：各节点启动时刻不齐，聚合 QPS 会被"预热/收尾"稀释。
- `remote_exec.zig` 把 ssh/scp 的引号规则收成**唯一来源**并回传远端 stderr/exit 码——
  否则"远端没跑起来"在控制机上只显示为一个无信息量的非零码。
- 2026-12 起 `[cluster]` 新增 `ssh_user`（默认 `root`）、`remote_bin`（默认 `/usr/local/bin/zlbench`）、
  `agent_mode`（默认 `false`）与 `agent_port`（默认 `9091`）；Agent 侧并发任务数由
  `ZLBENCH_AGENT_MAX_TASKS` 或 `--max-tasks` 控制（默认 1，上限 16，超限返回 HTTP 429）。
- 构建期可按子系统裁剪：`-Dwebui=false`、`-Dagent=false`、`-Dorchestrator=false`（默认均为 `true`），
  用于生成只含发压内核的最小二进制。
- 聚合口径限制：跨节点分位数是**加权近似**（zlbench wiki [12 §4](../../zlbench/docs/wiki/12-known-limitations.md)），不是精确全局分位。

## 6. 对外门禁契约：CI 真正吃的是这几个端点

| 端点 | 语义 |
|------|------|
| `POST /api/v1/benchmark` | 提交一次带 SLA 的压测；CI 模板的主入口 |
| `GET /api/v1/jobs` / `/api/v1/jobs/{id}` | 任务列表 / 状态轮询（响应含 `poll_url`，异步语义） |
| `GET /api/v1/jobs/{id}/{summary.md,report.html,metrics}` | 三种导出：人读 Markdown、HTML 大屏、Prometheus |
| `GET /api/export`、`GET /metrics` | 指标直通 |
| `GET /api/status`、`/api/cluster(/nodes)` | 引擎与集群健康 |
| `/api/start`、`/api/stop`（旧路径） | 兼容别名，与 `/api/v1/*` 并存 |

CI 侧的门禁契约极简：直接 `POST /api/v1/benchmark`（原 `zlbench/ci/` 下的脚本与流水线模板已移除）：

```bash
curl -X POST "${ZLBENCH_HOST}/api/v1/benchmark" -d '{
  "project":"...", "target_url":"...", "scenario":"adaptive",
  "concurrency":1000, "duration_s":10,
  "sla":{"max_p99_ms":20, "min_qps":100.0, "max_error_rate":0.1}}'
# HTTP 200 → PASS(exit 0)；否则 FAIL(exit 2)
```

- **默认目标写死在这套内网 IP**（`ZLBENCH_HOST=http://192.168.2.149:8091`、`TARGET_URL=http://192.168.2.148:8080/`），
  全部可用环境变量覆盖；流水线侧按上例直接 curl 该端点即可，仓库不再附带 CI 模板。
- SLA **三元组**（`max_p99_ms / min_qps / max_error_rate`）+ 本地 `[baseline]` 回归三元组，
  是生态里唯一把"性能退化"变成**可判真伪的布尔量**的机制。

## 7. 控制面安全护栏（三个风险面）

[security/guard.zig](../../zlbench/src/security/guard.zig) 头部把风险面列全了：

| 面 | 护栏 |
|----|------|
| 绑定面 | ui/agent **默认只听回环**；绑到非回环地址且**未配令牌 → 打印 `[WARN]` 后继续启动**（2026-12 起由 fail-closed 改为告警放行） |
| 目标面 | `target_url` 是用户可控输入 → 挡云元数据/链路本地地址（**SSRF 取 IAM 凭证**的经典路径），支持 `ZLBENCH_TARGET_ALLOWLIST` 收敛（`host` / `host:port` / `10.*` 前缀通配 / `*`；未设置=不限主机但仍挡元数据） |
| 证据面 | 拒绝原因**原样回给调用方**（`Verdict = {allowed, bad_scheme, metadata_endpoint, not_allowlisted}`），否则 CI 只看到「400 无理由」 |

注释里那句「**宁缺毋滥：不猜业务意图，只拦公认危险目标**」是与 [07](07-backend-drivers.md) §1「后端 init 失败即 exit，不自动回退」同一种取向。
允许scheme 集合：`http/https/ws/wss/grpc/grpcs`（`schemeAllowed`）。
回归入口：`scripts/test_controlplane_security.sh`（已在 CI 里）。

## 8. `plugins/` 的真实形态：被测服务接入 Profile（文档），不是代码插件

```bash
find zlbench/plugins -type f          # → 只有 4 个 README.md
#   envoy/ generic_http/ nginx/ zlstack/
```

四个"插件"目录里**没有任何可执行代码**，只有面向不同 SUT 的观测对接说明。
`plugins/zlstack/README.md` 列的四项能力（RSS Toeplitz 分布检查、XSK UMEM 水位验证、
`bpftool map dump name xdp_ports` 端口预留确认、UDS 注册 + SHM 流水线健康）实际全靠
**zlstack-cli 的视图**（`bpf-state` / `flow` / `ss` / `pipeline`，[11](11-sdk-and-cli-toolchain.md) §8.2）读取，zlbench 本身不解析它们。
已在 2026-12-21 明确定位为「被测服务接入 Profile（文档）」：`plugins/README.md` 与 `zlbench/docs/wiki` 索引更名，[16-生态级已知限制](16-known-limitations.md) §4.2 关闭。

## 9. zlstack 侧如何"用" zlbench（分发与降级）

`zlstack/scripts/run_6ip_*.sh` 系列的统一模式：

```bash
USE_ZLBENCH="${USE_ZLBENCH:-1}"                     # 默认优先 zlbench
if [[ "$USE_ZLBENCH" == "1" ]]; then
    sync_zlbench_to "${GEN1}" || USE_ZLBENCH=0      # 同步失败 → 自动降级
    sync_zlbench_to "${GEN2}" || USE_ZLBENCH=0
fi
if [[ "$USE_ZLBENCH" == "1" ]]; then ... zlbench 路径 ... else ... wrk 路径 ... fi
```

两个判读要点：

1. **脚本会把编译好的 zlbench 推到发压机上**（发压机只需要有 OS，不需要装 Zig），
   `run_6ip_h3_bench.sh` L34 还额外要求 `$ZLBENCH_BIN` 存在，否则 `USE_ZLBENCH=0`。
2. 降级到 wrk 后**并发与在途流模型完全不同**（wrk 是连接级并发，zlbench H2/H3 是连接×流），
   所以 `USE_ZLBENCH=0` 跑出来的数字**不能与 zlbench 轮次直接比**——
   `dual-host-benchmark.md` 里同一表格里两种模式并存时，必须看命令行的 `USE_ZLBENCH` 标记（[14](14-performance-baseline.md) 判读规则）。

本地/CI 验证入口：

```bash
cd zlbench
zig build test --summary all                 # 201 条静态声明的用例
bash scripts/test_release_smoke.sh           # 产物级冒烟
zlbench init -o /tmp/zlbench_init.toml       # 配置生成面
python3 scripts/test_cli_gate.py             # CLI 参数面门禁
bash scripts/test_controlplane_security.sh ./zig-out/bin/zlbench
bash scripts/test_exporters.sh && bash scripts/test_integration.sh
bash scripts/h3_interop_smoke.sh             # 第三方 aioquic 对照（不入门禁）
```

构建前置：ngtcp2（`-Dngtcp2-prefix` 默认 `/usr/local`、`-Dngtcp2-lib` 显式覆盖、`-Dstatic-ngtcp2` 默认 true），
头文件解析「`<prefix>/include` 优先 → `/usr/include` 兜底 → `../zlquic/src/engine/ngtcp2` 补充」（build.zig L7、L153）；
build.zig L70 还专门写了一段"新人往往先去翻 zlquic 源码"的三种修法提示——**配置期就把失败拉近源头**，
与 [08](08-zlink-engine-integration.md) §4.2 的钳制策略同构。

## 10. zlbench 自身限制（生态视角摘要，完整清单见其 wiki 12）

| 条目 | 对生态判断的影响 |
|------|------------------|
| HTTP/3 实验性，不纳入硬门禁 | H3 数据只能作趋势参考，不能当回归红线 |
| 事务链（transaction）是原型 | 多步业务流压测当前需外部编排 |
| TLS 证书校验默认关闭（opt-in） | 测的是握手性能，不代表链信任验证通过 |
| 分布式聚合为加权近似 | 跨节点 P99 是近似值，勿与单机 P99 等同 |
| Agent 并发任务上限 16 | 大规模端口×任务矩阵需多 Agent 分片 |
| 运行时零脚本依赖；但 `scripts/` 与 `ci/` 存在（**不参与产品运行时**） | README 已专门做「口径说明」，避免"零依赖"被误读成"仓库无脚本" |

## 相关页面

- [zlbench 项目 Wiki](../../zlbench/docs/wiki/Home.md)（CLI 参考 / 场景 / 集群 / Web API / 部署 共 24 页）
- [14-性能基准与解读原则](14-performance-baseline.md)（数据的可信判据与 Append-Only 规范）
- [13-构建系统与测试门禁](13-build-test-gates.md)（zlbench 在跨仓门禁里的位置）
- [07b-AF_XDP 与 DPDK 对比与选型](07b-backend-selection.md)（本文引用的实测轮次与拓扑）
- [15-运维 Runbook 与脚本入口](15-operations-runbook.md)（`run_*_bench.sh` 全家福）
- [16-生态级已知限制与负面清单](16-known-limitations.md) §4

## 编写依据

- 规模与依赖：`find zlbench/src -name '*.zig' | xargs wc -l`（**110 文件 / 35,128 行，2026-12-31**；顶层静态测试 272 命名 + 2 匿名）；`build.zig.zon`（`.version="0.5.0"`，dep 仅 `zlcore`/`zlquic`）；`build.zig` 的 `webui/agent/orchestrator` 裁剪选项。
- 后端硬编码：`zlbench/build.zig` L172–177（`.backend = .posix` 及注释）；对照 `zlstack-sdk/build.zig` L14–18。
- 引擎与场景：`src/engine/*`、`src/proto/*`、`src/scenarios/*` 文件清单（`find` 实测）；`proto/http_request.zig` 头注释；README「平台架构全景」目录树与口径说明。
- 度量与报告：`src/{stats,report}/*` 清单；`grep -rn '^test "' src | wc -l` → 201。
- 集群：`src/orchestrator/*.zig` 头注释；`zlbench.toml`（`[target]/[cluster]/[[cluster.generators]]/[ladder]/[soak]/[sla]/[baseline]` 全文）；`zlbench_jobs.jsonl`（12 行）；`src/agent/agent.zig`（9091、任务槽上限 16 见其 wiki 12 §6）。
- API 与门禁：`src/webui/routes.zig` L96–146、L413–415、L535–537、L837；`POST /api/v1/benchmark` 的 200/412 判定。
- 安全：`src/security/guard.zig` L1–40；`scripts/test_controlplane_security.sh`；CI 步骤 `.github/workflows/ci.yml` L36–98。
- 分发与降级：`zlstack/scripts/run_6ip_{multi,h2,h3}_bench.sh` L32–82（`USE_ZLBENCH` 与 `sync_zlbench_to`）。
- 限制条目：`zlbench/docs/wiki/12-known-limitations.md` §1–§10。

## 2026-12 新增能力（源码核查）

- **服务端采样**（`71c3fc9`）：`--server-mgmt-socket` / `--server-stats-output` / `--server-timeseries`，通过 zlstack 管理面 `show app-runtime-json` 周期采样（`stats/server_sample*.zig`），解析失败标记为失败状态。
- **客户端/服务端时序配对**（`a6de601`）：`--timeseries` + `--pair-output`（`report/server_pairing.zig`），按 REALTIME 墙钟对累计计数器插值对齐窗口；分布式时序由 `orchestrator/dist_timeseries.zig` 汇总并附节点标识；限速连接轮转修复饥饿。
- **产物索引**（`71c3fc9` / `ea2fec1`）：`--artifact-index` 输出 JSON manifest，保留源有效性判定。
- **控制面安全恢复 fail-closed**（`60351ba`/`054ab27`/`22af44f`）：非回环且无 `ZLBENCH_API_TOKEN` 拒绝启动（退出码 2，仅 `ZLBENCH_INSECURE_UNAUTH_BIND=1` 旁路）；Host/同源/JSON Content-Type 校验（403/415）；GET `/api/*`、`/metrics`、`/ws/realtime` 与导入端点要求鉴权；SSH `host_key_policy` 默认 `accept-new`；服务端 0-RTT 后握手解析错误不再吞掉。
- 详见 [zlbench/docs/wiki/07-metrics-measurement.md](../../zlbench/docs/wiki/07-metrics-measurement.md) 与 [09-security.md](../../zlbench/docs/wiki/09-security.md)。
