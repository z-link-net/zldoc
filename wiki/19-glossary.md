# 19 术语表与量化口径

> **文档状态：CURRENT（2026-12-31 源码核查）**
> 两件事：**这个生态里的词到底指什么**（含三个真歧义词），以及**任何"多少"都必须带的口径与复现命令**。
> 阅读其他页面遇到术语时回这里查；引用数字做汇报前务必看 §4。

## 1. 角色与分层（最容易被混用的三个名字）

| 术语 | 指什么 | 不是什么 |
|------|--------|----------|
| **zlink** | L3 **协议引擎**库：TCP/UDP/ICMP 状态机、拥塞控制、会话表、DoS 防护。**纯用户态栈实现** | 不是守护进程，不含网卡驱动，不可独立运行 |
| **zlcore** | L2 **抽象层/双后端门面**：socket trait 契约（`isSocketApi` 23 方法）、TLS/crypto provider、POSIX 与 zlstack 两套 impl | 不是协议栈；它把"用内核栈"和"用 zlstack"统一成一个 API |
| **zlstack** | L2 **守护进程**（`zlstackd`）+ 驱动后端（AF_XDP/DPDK/TAP）+ 共享内存数据面 + 管理观测面 | 不是 SDK；应用不直接链接它，而是经 IPC/SHM 与之协作 |
| **daemon / App** | daemon＝`zlstackd`（唯一持有网卡与 UMEM 的进程）；App＝链接 SDK 的业务进程 | App 不是"客户端工具"，它有独立的 SHM 区与 fd 语义 |
| **driver / backend / mode** | 三个词各有所指，见 §1.1 | — |

### 1.1 "backend"、"driver"、"mode" 的分工（混用即口径错误）

| 词 | 取值 | 定义处 | 作用范围 |
|----|------|--------|----------|
| `backend` | `af_xdp` / `dpdk` / `tap` | `zlstack/src/config.zig`（`Config.global.backend`），`zlstack.toml` L40 区段 | **daemon 侧**网卡数据面选择，决定是否走 UMEM 借出（[05](05-shared-memory-dataplane.md)） |
| `driver` | `user` / `user-direct` / `kernel` / `posix` | `zlwebserver/src/main.zig` L546–556，默认 **`user-direct`** | **App 侧**走 zlcore 用户态还是内核 socket（[10](10-applications.md)） |
| `Mode`（压测） | `native` / `af_xdp` / `af_xdp+xdp_redirect` | `zlstack/docs/dual-host-benchmark.md` §4 九字段之一 | **一次测试记录的拓扑档位**，`native` 是内核栈对照组（[14](14-performance-baseline.md) §2） |
| `tier` | `tier1..tier3`（含 `tier3_af_xdp_generic`） | 后端硬件适配矩阵（[07](07-backend-drivers.md) §3） | AF_XDP 零拷贝能力分级；tier3 目前是**预留档位** |

> 典型事故：用 systemd unit 部署（`ZLWEBSERVER_DRIVER=user`）去比对 §19/§21 的 `user-direct` 数据 ⇒ 结论无效。

## 2. 数据面与驱动术语

| 术语 | 含义 | 出处 |
|------|------|------|
| **UMEM** | 用户态注册的大页内存池，网卡 DMA 直接落到这里；整个 UMEM 属 daemon，App 通过借出机制拿帧 | `zlstack/src/backend/af_xdp/umem.zig` |
| **XSK / xsk_socket** | AF_XDP socket 实例，绑定 (网卡, 队列)，持有四条环 | [05](05-shared-memory-dataplane.md) |
| **fill / rx / tx / completion** | 四环：用户投缓冲→内核收→用户发→内核完成。任何一环堵即丢包或挂死 | 同上 |
| **`xdp_desc` vs `xdp_frame`** | desc＝零拷贝（只传地址+长度，需驱动支持）；frame＝拷贝到 UMEM（Generic 模式）。这是 tier 分级的物理根据 | [07b](07b-backend-selection.md) |
| **`zc_policy=require`** | 零拷贝策略取"硬性要求"：不支持就退出，**不静默回落**（fail-closed 在驱动层的体现） | [07](07-backend-drivers.md) §1 |
| **`xdp_ports` / `xsks_map`** | bpffs 上的 pinned map：前者按端口投递、后者按队列绑定 XSK。`unmount` 残留会导致下次加载失败 | `build_bpf.sh`、`zlstack-cli bpf-state` |
| **Toeplitz key / RSS** | 网卡多队列哈希；`verify_rss_distribution.sh` 证明多源 IP 真被打散到多队列（多 VIP 打流的前提） | [12](12-zlbench-verification.md) §5 |
| **busy poll** | 用户态忙轮询替代中断/`poll()`；`SO_BUSY_POLL` + `BPF_MAP_TYPE_QUEUE` 的 `xdp_hw_rx` 消费 | [07](07-backend-drivers.md) |
| **EAL / PMD / vdev** | DPDK 运行时初始化 / 轮询模式驱动 / 虚拟设备。`net_af_packet` 是 vdev（仍过内核），`net_ixgbe`+`vfio-pci` 才是真旁路 | [07b](07b-backend-selection.md) §6 |
| **claimant** | daemon 重启/崩溃后，App 侧认领并重建共享内存所有权的恢复路径 | [06](06-end-to-end-flows.md) §6 |
| **shim** | 只做 `@import` 转发的小文件。**正常分层**（`tls_record.zig` 10 行被 557 行的 `tls_engine.zig` 消费）与**残骸**（`sm_crypto.zig` 12 行零引用）都叫 shim，须按引用关系判定 | [16](16-known-limitations.md) §3.5 |

## 3. ABI / 契约 / 门禁术语

| 术语 | 含义 | 为什么重要 |
|------|------|-----------|
| **extern struct** | Zig 的 C 布局结构体，跨进程共享内存的唯一真值来源 | 配合 `@sizeOf`/`@offsetOf` comptime 断言，尺寸错位在**编译期**就炸 |
| **witness 模块** | 用一个空模块证明某段代码"可达"（被引用才会编译） | 用来证明契约真的被消费，而不是"定义了但没人用"（[13](13-build-test-gates.md)） |
| **`addFail`** | build.zig 里把某步骤显式设为失败 | 缺依赖时**让构建失败**而不是跳过（如 SDK 未传 `-Dzlstack-lib-dir` 时 C 测试） |
| **provider 符号矩阵** | 按后端列出必须存在的 C 符号（`zstack_*` / `zlstack_*`）并逐一校验 | 防止"链接期符号缺失被推迟到运行期" |
| **`zstack_*` vs `zlstack_*`** | 前者＝SDK/App 的公开门面；后者＝daemon↔zlcore 的内部 dummy 契约符号 | 名字前缀即 ABI 边界，混用会绕过 ABI 校验 |
| **`isSocketApi`（23 方法）** | zlcore socket trait 的最小契约集合，编译期校验后端是否满足 | `peerAddr` **被明确排除**（L23 注释）⇒ 属"可选能力"，双后端行为可分叉（[17](17-security-boundaries.md) §8） |
| **`@hasDecl` 能力探测** | 编译期判断类型是否有某方法，用于可选能力 | 契约层要求的正确写法，胜过运行期 if/else |
| **fail-closed / fail-open** | 判定失败时**拒绝**为 closed（正确取向）；**放过**为 open（缺陷） | 反例：`test_rate_1000.sh` 的 `bc ... \|\| echo 0` 让缺失 P99 直接通过（[14](14-performance-baseline.md) §6） |
| **接线（wired）** | 配置/能力从入口一路走到**真正改变运行时行为的消费点** | 「有字段」≠「已接线」。断点分三层：**入口不存在**（无此字段却设了 env）、**读了不往下传**（不写进引擎参数）、**传了没人读**（getter 零调用）——逐层定位方法见 [20](20-configuration-wiring.md) §6 |
| **死配置** | 字段有默认值、也能被 toml/env 写入，但**无任何生产代码读取点** | 判定必须**区分写入点与读取点**（定义行、TOML 解析结构、`cfg.x = v` 赋值都是 grep 命中，但都不算消费）；自动分层统计只会多报不会漏报，所以死字段数是**下界**；同名字段会被算重，“已消费”是**上界**（[20](20-configuration-wiring.md) §3） |
| **零消费 / 写入即丢失** | setter 与入口都存在且返回成功，但对应存储位置**没有读取点** | 与“未实现”不同：调用方无法从返回值察觉。历史实例：`zstack_set_max_connections`（已在 2026-12-06 改为返回 `ZLSTACK_CONFIG_NOT_SUPPORTED`）；现例：`set_tls_crypto`（[16](16-known-limitations.md) §2.1） |
| **错误码三套词表** | ABI 的 `ZLSTACK_ERROR_*`（负值）/ Zig `error.X` / 运维面的 POSIX `errno`，三层各说一套 | 数值相近但含义不同：`-2` 是 `BAD_FD`，`errno=2` 是 `ENOENT`。跨面排障必须先确认在看哪套（[21](21-error-semantics.md) §3.5） |
| **WOULD_BLOCK 不是错误** | `-1` 表示“现在不能做，稍后重试”，ABI 头文件明确要求调用方 spin/yield/select | 计入失败率会得出错误结论；不计也不重试则丢数据（[21](21-error-semantics.md) §2.1） |
| **shrink guard** | 测试数低于下限即失败，而非高于才成功 | `CI_GATE_MIN_TESTS=660`（`ci_gate.sh` L67）：测试**变少**是回归信号 |
| **棘轮（ratchet）** | 只允许单调改善的阈值（如告警数、覆盖率下界） | 允许临时劣化但必须显式登记，配合白名单 |
| **白名单 + 到期日** | 已知豁免项带 `2026-12-31` 之类期限 | 过期未处理即门禁失败，防止豁免变永久 |
| **`TEST_GATE_RESULT`** | 供 `validate_ci_test_summary.py` 解析的机器可读记录行（字段集固定、`strict_skips must be true`） | **CI 统计的是实际执行数**，与源码 grep 的声明数是两个口径（§4.2） |
| **provenance 四元组** | `commit=` / `binary_sha256=` / `config_digest=` / `backend_effective_mode=` | 让一个性能数字可归因到具体 binary 与配置 |
| **quiescent（静默）** | 负载停止后再采样，要求 `cq_completion==tx_submit` 且 `tx_region_used==0`、`live==0` | 区分"排干了"与"快照恰好取早了" |
| **守恒（invariant）** | 计数字段之间必须成立的等式组（TX 描述符 13 字段、连接生命周期 6 字段） | 比"数字好看"更强的正确性证据 |

## 4. 量化口径速查（每个数都带复现命令）

> 统计时间 2026-12-31。**口径不同结果会不同**，所以每条都写清"怎么数的"。

### 4.1 代码规模（口径：`<repo>/src` 下 `*.zig`，含注释与空行）

| 仓 | `.zig` 文件 | `src` 行数 | 命名 `test "…"` | 匿名 `test {}` |
|----|------------|-----------|----------------|----------------|
| zlstack | 369 | 109,105 | 946 | 5 |
| zlink | 92 | 33,892 | 298 | 7 |
| zlbench | 110 | 35,128 | 272 | 2 |
| zlcore | 99 | 33,774 | 285 | 3 |
| zlwebserver | 114 | 23,920 | 283 | 2 |
| zlquic | 59 | 32,877 | 314 | 5 |
| zlstack-cli | 47 | 14,805 | 178 | 2 |
| zlstack-abi | 32 | 8,854 | 169 | 1 |
| zlstack-sdk | 21 | 3,615 | 41 | 1 |
| zldns | 20 | 3,372 | 28 | 1 |
| **合计** | **1,011** | **331,170** | **3,136** | **29** |

```bash
for d in zlstack zlink zlbench zlcore zlwebserver zlquic zlstack-cli zlstack-abi zlstack-sdk zldns; do
  loc=$(find $d/src -name '*.zig' -print0 | xargs -0 cat | wc -l)
  tn=$(grep -rh '^test "' $d/src | wc -l)
  ta=$(grep -rh '^test {' $d/src | wc -l)
  printf "%-13s loc=%-8s named=%-5s anon=%s\n" "$d" "$loc" "$tn" "$ta"
done
```

**三条必须知道的口径限制**：

1. 只统计 `src/`。`zlbench` 的入口、`zlstack-sdk` 的 `bindings/`（C/Python/Go/Node）、各仓 `tests/`、
   `zlstack/test/`、`benchmark/`、`bpf/`（C）、`scripts/`（Shell/Python）都**不在表内**。
2. `grep -rh '^test "` 数的是**源码里声明的测试块**，不等于 CI 执行数：条件编译排除、`skip`、
   以及 `zig build test` 的测试集选择都会造成差异。CI 侧权威口径是 `TEST_GATE_RESULT` 行（§3）。
   `CI_GATE_MIN_TESTS=660` 是**下界护栏**，不是"实测 660"。
3. `wc -l` 含注释与空行，**不是**"有效代码量"；跨语言（C 的 eBPF、Shell 脚本）无统一口径，故不合并。

上一版（2026-10-31）的 651 文件 / 214,360 行 / 1,848 命名块已不再适用；增长主要来自模块拆分
（zlstack 后端、zlwebserver 核心、zlquic native、zlbench agent）与新增测试。引用时只需要区分
**命名/匿名/是否含 `tests/`** 三种口径，不要再沿用旧的“四个口径”数字。

### 4.2 文档与工具规模

| 量 | 值 | 口径与命令 |
|----|----|-----------|
| 全生态 Markdown | 317 | `find . -name '*.md'` 排除 `.zig-cache`/`zig-pkg`/IDE 生成目录（`.qoder`/`.kilo*`/`.trae`/`.gemini`/`.claude`/`.planning`/`.vscode`/`.code-review-graph`） |
| `docs/` 路径下 | 230 | 上式再加 `-path '*/docs/*'`（含根 `docs/` 与各仓 `docs/`；不含各仓 README） |
| 生态层 wiki | 24 页 | `ls zldoc/wiki \| wc -l` → 24（Home + 01–22 + 07b + 23 风格残片） |
| 各仓 wiki 页数 | 15–27 | 见 [18](18-doc-navigation.md) §2（zlwebserver 27 最多，zlstack-abi 15 最少） |
| zlstack 脚本 | 磁盘 94 个 `.sh/.py` | `ls zlstack/scripts/*.{sh,py} \| wc -l`；`./scripts/zlstack.sh list --check` 校验 README 索引一致性 |
| `zlstack-cli` 子命令 | **25**，分 4 组 | `grep -c '\.name = "' zlstack-cli/src/command_table.zig` → 25；分组与命令表以 `command_table.zig` 为唯一来源 |
| 权威基准文档 | 1,687 行 / 24 个 H2 | `wc -l`、`grep -c '^## '` |

### 4.3 指标术语（压测侧，全部为 zlbench / wrk 输出语义）

| 术语 | 定义 | 陷阱 |
|------|------|------|
| **QPS / Requests/sec** | 单位时间**成功完成**的请求数 | wrk 与 zlbench 统计口径不同；`USE_ZLBENCH=0` 降级 wrk 后不可与 zlbench 数据同表（[16](16-known-limitations.md) §4.4） |
| **RPS** | 同义，但 `POST /api/v1/benchmark` 门禁语境指**固定速率**测试的目标速率（§19 的 451 RPS 事故即"发压端被限速"） | 看到 RPS 先确认是"目标速率"还是"实测吞吐" |
| **P50/P99/P99.9** | 延迟分位数；zlbench 用 **ddsketch** 可合并草图估算 | 分位数是**估算**，样本不足时高位数抖动大；`verify_qps_sample` 要求 p99 非空非零 |
| **error rate** | `errors*100/requests`，且必须按 connect/read/write/timeout **分桶** | `verify_result_accounting` 校验报告自洽性（±0.05）；总错误率会掩盖"只有 connect 失败"这类结构性问题 |
| **concurrency** | 并发连接数（不是连接总数）；容量测试按 `10k/20k/50k/75k/100k/131k` 梯度 | 与 App 数交叉时口径会变：`baseline.json` 的 5k/10k 是 1-App、20k+ 是 4-App（[16](16-known-limitations.md) §5.5） |
| **saturation** | zlbench `stats/saturation.zig` 判定**发压端自身**已饱和 | 发压端饱和时，测得的 QPS 是发压上限，不是 SUT 上限（[14](14-performance-baseline.md) §4 原则 4） |
| **`XDP_TOTAL` / `XDP_DIAG`** | 有效性证据：流量是否真走零拷贝；`XDP_DIAG` 为 13 字段逐队列记录 | 缺它就无法排除"悄悄回落内核"；`backend_effective_mode` 与 `backend_fallback_must_be_false` 配套 |
| **live / established / pending** | 生命周期计数：`live==alloc-destroy`、`established<=alloc`、`close_pending_gc==close-destroy` | 静默后 `live>0` 是**泄漏**，不是"瞬时值"（`verify_conn_lifecycle_line`） |
| **offload** | 卸载。**校验和卸载是硬件真的**（`offload_rx_checksum` + `OL_RX_CSUM_OK`）；**TSO 在 AF_XDP 上是软件 GSO 分段** | `zlstack.toml` 三处 offload 注释写"默认 true"而值为 `false`；§19 的"硬件卸载全链路贯通"不能当硬件 TSO 证据（[16](16-known-limitations.md) §3.3/§3.4） |

## 5. 三个真歧义词（在本生态里会读错）

| 词 | 义项 A | 义项 B | 判别方法 |
|----|--------|--------|----------|
| **RSS** | **R**eceive **S**ide **S**caling：网卡多队列哈希分流（`verify_rss_distribution.sh`、Toeplitz、CLI `top` 的"RSS 分流"面板） | **R**esident **S**et **S**ize：进程常驻内存（容量门禁「每连接 RSS ≤512KB」、`rss_max_growth_pct`、SOAK「RSS 增长 <10%」） | 上下文出现队列/哈希/网卡 → 义项 A；出现 KB/%/进程 → 义项 B |
| **provider** | zlcore **crypto provider**：TLS/HMAC/AES/SM 算法后端（zlquic 也经它取国密+后量子） | 构建期 **provider 符号矩阵**：ABI 符号存在性门禁 | 谈算法/密码 → 前者；谈 CI/符号 → 后者 |
| **注册（register）** | App 向 daemon 注册 socket/共享内存（控制面 `RegisterReq`，[04](04-control-plane-ipc.md)） | 多 App 压测里的 `runtime_slot` 身份注册（`/var/run/zlstack/app-runtime` 快照，[14](14-performance-baseline.md) §5.3） | "注册失败"要先问是 IPC 层还是身份槽位——后者错会伪装成"扩容有效" |

## 6. 文档状态术语

`CURRENT` / `TARGET` / `RUNBOOK` / `HISTORICAL` / `⚠️ 内容滞后` 五种，定义与校验方式见
[18](18-doc-navigation.md) §3。特别地：`TARGET` = 方向已定但未实现；`p0/p1/p2-*.md` 用
**`CURRENT / TARGET` 双标记**，意思是"规范边界当前有效、实施细节尚未落地"。

## 7. 编写依据

| 主张 | 坐标 |
|------|------|
| 各仓文件/行数/测试数 | §4.1 的 for 循环命令，`<repo>/src` 下实测输出 |
| `CI_GATE_MIN_TESTS=660` 与 `TEST_GATE_RESULT` 字段契约 | `zlstack/scripts/gate/ci_gate.sh` L67、L79；`zlstack/scripts/gate/validate_ci_test_summary.py` L8–L53（`SUMMARY_RE`/`FIELDS`/`strict_skips must be true`） |
| backend / driver / Mode 三词分工 | `zlstack/src/config.zig`（`Config.global.backend`）、`zlstack.toml` L40 区段；`zlwebserver/src/main.zig` L546–556；`zlstack/docs/dual-host-benchmark.md` §4 九字段；`zlstack/scripts/baseline.json` `backend_effective_mode` |
| `isSocketApi` 23 方法不含 `peerAddr` | `zlcore/src/traits/socket.zig` L21–L24 |
| `XDP_UMEM_REG` 多线程阻塞与全局自旋锁 | `zlstack/src/backend/af_xdp/umem.zig` L6–8 |
| 28 个 gate 函数、四元 provenance、守恒判据 | `zlstack/scripts/lib/benchmark_gate_lib.sh`（L38–52、L110–121、L226–241、L188–202） |
| 25 个 CLI 命令与 GROUPS 单一来源 | `zlstack-cli/src/command_table.zig` 的 `GROUPS` / `COMMANDS`；`main.zig` 只消费命令表 |
| zlbench saturation / ddsketch / environ | `zlbench/src/stats/`（见 [12](12-zlbench-verification.md) §4） |
| TSO 软件 GSO、offload 注释矛盾、`zc_policy=require` | `zlstack.toml` L214–L230、`zlink/src/core/engine_session_api.zig` L725–727、`zlstack/src/config.zig` offload 默认段 |
| MD 计数口径 | §4.2 命令实测（317 / 230 / 24 页） |
| 术语歧义 RSS 两义 | 义项 A：`zlstack/scripts/diag/verify_rss_distribution.sh`、`zlstack-cli` `top`；义项 B：`benchmark_conn_capacity.sh` 每连接 RSS 判定、`baseline.json` `resource_drift_limits.rss_max_growth_pct` |
| 脚本计数三口径不等 | `ls zlstack/scripts/*.sh zlstack/scripts/*.py \| wc -l` → 70；`./scripts/zlstack.sh list` → 76；README 反引号脚本名去重 → 121；`list --check` → 退出码 0 |

## 相关页面

- [18-文档地图与导航](18-doc-navigation.md)：术语出现处的文档定位（本页§4 的多数命令来自它的口径）
- [20-配置项接线全表](20-configuration-wiring.md)：“接线/生效/零消费”在本页只定了词，具体字段去向在该页
- [14-性能基准与解读原则](14-performance-baseline.md)：RSS 两义、quiescent、梯度口径的使用现场
- [13-构建系统与测试门禁](13-build-test-gates.md)：`CI_GATE_MIN_TESTS`、守恒不变式、棘轮等术语的定义源
- [16-已知限制清单](16-known-limitations.md)：多个同名能力在不同仓的实效差异
