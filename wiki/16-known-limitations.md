# 16 生态级已知限制与负面清单

> **文档状态：CURRENT（2026-12-11 源码核查）**
> 本页只登记**跨两个及以上子项目**的限制、断层与误导项。每条都有源码坐标，可复核。
> 单仓内部限制以各自 `docs/wiki/12-known-limitations.md`（或同名页）为准，本页不重复。
> **本页不使用"待优化""后续增强"这类修饰**：未接线的就写未接线。

## 1. 登记口径

| 级别 | 含义 | 判据 |
|------|------|------|
| **P0 误导** | 文档/注释/符号让人以为能力已生效，实际不生效 | 有正面声明 + 有反证代码 |
| **P1 断层** | 契约齐备但链路未接（ABI/IPC 有声明，daemon/门面不消费） | 声明侧可 grep 到，消费侧 grep 不到 |
| **P2 缺口** | 明确未实现/默认关闭/覆盖面不足，**行为可预期** | 代码或文档自己承认 |
| **P3 口径** | 事实无错，但引用时容易被误读 | 统计口径、阈值来源、拓扑差异 |

各仓自有清单入口见 §9。

## 2. P1 断层：跨进程契约与驱动层的"声明有、链路无"

| # | 项 | 级别 | 证据 | 影响 |
|---|----|------|------|------|
| 2.1 | **`set_tls_crypto`（IPC 类型 15）未接线** | **部分收口（2026-12-06）** | 契约与结构体齐备：`zlstack_tls_crypto_info_t` = **80 B**；daemon handler 现在显式回 `SetTlsCryptoResp{status=NOT_SUPPORTED}`，不再当作未知消息断连；硬件 Inline TLS 卸载仍未实现 | 调用方会得到明确的不支持结果，而不是连接断开或伪成功 |
| 2.2 | **P2 统一驱动 `NicQueueEngine(DriverImpl)` 未进生产** | P1 | 编译期单态化引擎与契约已完成，但**目前只在 `unified_driver_test.zig` 实例化**；运行期仍走 vtable 后端选择（`bootstrap.zig` L138 `backend_select.select(...)`）——见 [07](07-backend-drivers.md) §2、[07b](07b-backend-selection.md) §决策表 | 抽象层收益（零开销单态化）尚未体现在生产数据面；新后端接入方式与运行期路径不一致 |
| 2.3 | **`tier3_af_xdp_generic` 是预留档位** | P2 | 枚举已定义，但**硬件适配矩阵中无任何驱动映射到它**（[07](07-backend-drivers.md) §3） | Generic/SKB 模式的兼容性承诺尚无落点 |
| 2.4 | **DPDK `rte_eth` 硬件路径此前长期标"待验证"** | P2→部分闭环 | README 定性「已实现（af_packet vdev），`rte_eth` 硬件路径待验证」；§23（2026-10-28）已给出原生 PMD 双机实测与三处根因修复（[07b](07b-backend-selection.md) §6.2） | 结论已从"未验证"变为"已实测但仍晚于 AF_XDP 一轮"；两表不可混读 |
| 2.5 | **DPDK 后端 `BackendOps` 少两个槽位** | P2 | trait 定义 13 个槽位；`af_xdp.ops` 14 项、`dpdk.ops` 11 项，缺 `flushTxKick` 与 `processCompletions`（[07](07-backend-drivers.md)、[13](13-build-test-gates.md) §相关） | 依赖这两个能力的路径在 DPDK 下不可用；`processCompletions` 的作用是"防止 TX completion 堆积导致系统挂死" |
| 2.6 | **DPDK 模式没有 UMEM 零拷贝借出通道** | P2 | `register.zig:configureAppLendRing` 曾盲目初始化 UMEM 借出栈导致 DPDK `error.BadFd`；现以 `config.global.backend == .af_xdp` **守卫**关闭该通道（§23 修复记录） | SDK 的零拷贝借用 API 在 DPDK 后端下不成立；应用需按后端分档（[05](05-shared-memory-dataplane.md)） |
| 2.7 | **SDK `Set_*` 语义已收口（2026-12-06）** | **已修复** | `zlstack-sdk/src/client.zig`：`set_log_level`/`set_logger`/`set_cpu_affinity`/`set_poll_timeout` 在 SDK 内真实生效；`set_max_connections`/`set_close_timeout` 返回 `ZLSTACK_CONFIG_NOT_SUPPORTED`（`0xFFFFFFFF`）；`set_numa_node` 返回 `NOT_SUPPORTED`。daemon/embedded provider 的调参链路仍按 [20](20-configuration-wiring.md) §4 分层理解 | SDK 不再伪造“配置成功”；daemon-owned 参数继续以 `zlstack.toml` 为准 |
| 2.8 | **`peerAddr` 被刻意排除在 `isSocketApi` 最小契约外** | P2 | `zlcore/src/traits/socket.zig` L23 注释：「`peerAddr` 是后端的『可选能力方法』，不纳入 isSocketApi 最小契约」（23 项不含它） | 依赖对端 IP 的 WAF/限流逻辑在双后端下行为不一致（[09](09-zlcore-dual-backend.md) §3） |
| 2.9 | **zlstack 未注入定制 `Platform`** | P2 | zlink 提供 `random`/`get_time_ns`/`log` 默认实现（`getrandom(2)`、`clock_gettime(MONOTONIC)` 走 vDSO、`std.debug.print` 到 stderr），注释明写「生产环境应通过 Platform 接口注入自定义实现」，而 **zlstack 未注入**（[08](08-zlink-engine-integration.md) §相关）。对比：拥塞控制是真注入的 | 引擎日志与随机源/时钟无法接入宿主体系；当前不构成缺陷，构成的是可观测性缺口 |
| 2.10 | **WAF 对端地址透传未落地：默认配置下 IP 黑名单在零拷贝后端不按 IP 生效** | **P1**（安全后果达 P0 级误导） | `zlcore/src/backends/zlstack/socket.zig` 的 `peerAddr()` 一期桩仍返 `null`（posix 侧返回真实 IPv4）→ `zlwebserver/src/filter/firewall.zig` 对 `peer_known=false` 走 `unknown_peer` 策略（默认 `.allow`）。2026-12 起可通过 `[firewall].unknown_peer = "reject"` 改为拒绝未知对端，但这是“全部拒绝”而非按 IP 黑名单。修复方案 `zlstack/docs/waf-peer-passthrough-abii-plan.md` 仍为 **TARGET / 待审** | 跨四仓组合缺陷：trait 层把 `peerAddr` 列为可选能力 + zlstack 后端返 null + 应用层默认 fail-open。默认配置下 `[firewall] blacklist` 在 zlstack 后端仍不产生拦截；UDP/H3 入向已带源，唯 TCP accept 路径缺失。展开见 [17](17-security-boundaries.md) §8 |

## 3. P2 缺口：默认关闭项与配置误导

> 口径澄清：这里的“没接线”**不等于**“字段没人读”。若按「任意 `.<字段>` 成员访问」扫全仓，每个字段
> 至少在 `config.zig` 自己的 TOML/env 映射里被访问一次（如 `cfg.adaptive_low_load_qps = v`），
> 那种统计**恒得“全部都读了”**、没有信息量。有信息量的口径是**分层看它走到了哪**
> （入口 → 解析 → 传递 → 消费）：2026-12-11 实测 177 个字段；上一版 2026-10-31 的全量人工复核中
> **24 个在 `config.zig`/单测之外零消费者**（172 字段基线），
> 其中 7 个连一个读取点都没有（只有定义与写入，§3.13）。分布与复现命令见 [20](20-configuration-wiring.md) §3、§5。
> 真缺口集中在三层：**env 指向的东西不在 `Config` 里**（`ZLSTACK_ENABLE_HUGEPAGE` 没有对应字段；zlink 的
> `max_syn_per_sec`/`max_half_open_connections` 也不属于 zlstack 的 `Config`，所以 `ZLSTACK_*` 碰不到它们）、
> **传到了结构体却没人读**（`adaptive_*` 三字段见 §3.14；`allowUdp`/`allowIcmp` 在引擎里零调用）、
> **读到了原子也没人取值**（`rtMaxTcpConn`/`rtTcpMslMs` 见 §2.7）。
> 注意前者不是“没做 env 机制”：`applyEnvFieldOverrides`（L1289）用 `inline for std.meta.fields(Config)`
> 自动覆盖**所有** `Config` 字段（含 `[]const u8`，故 `ZLSTACK_MGMT_PATH` 是生效的），详见 [15](15-operations-runbook.md) §6。

| # | 项 | 证据 | 备注 |
|---|----|------|------|
| 3.1 | **压力感知再均衡默认全关** | `zlstack/src/config.zig` L175/L179/L182：`pressure_aware_rebalance = false`、`pressure_aware_production_enable = false`、`pressure_aware_health_window_ms = 1000`；且 **`zlstack.toml` 里没有这三个键**（只能靠 env `ZLSTACK_PRESSURE_AWARE_*` 或手工补 toml） | 相关能力存在但不在默认路径上，压测数据不能归因于它 |
| 3.2 | **`offload_rx_gro` 默认关闭**（阶段 A/B 统一开关） | `config.zig` L358 = `false`；`zlstack.toml` L230 亦 `false`，注释要求「经 A/B 达标后开启」，并需事先 `ethtool -K <iface> rx-gro-hw on rx-checksum on`（能力探测见 `zlstack_doctor.sh`） | 未开启时 RX 大段聚合不生效 |
| 3.3 | **`zlstack.toml` 三个 offload 注释与值矛盾** | L214/216/218 的说明都写「(默认 true)」，而实际赋值 `offload_tx_ip_checksum = false`、`offload_tx_tcp_checksum = false`、`offload_tx_udp_checksum = false`；`Config` 默认值同为 `false` | 注释错、值对。`gen_config_reference.py --check`（ci_gate 阶段 9）只校验 `CONFIG_REFERENCE.md` 与 `src/config.zig` 一致性，**覆盖不到 toml 注释** |
| 3.4 | **AF_XDP 上 TSO 是软件分段，不是硬件卸载** | `zlstack.toml` L221–224 原文：「用户态 TSO（软件 GSO 分段）。AF_XDP xdp_desc 无 gso_size/TSO 元数据通道（ixgbe 无 XDP TX TSO），无法直通硬件」；`zlink/src/core/engine_session_api.zig` L725–727 同样写明「软件分段是本数据平面的唯一 TSO 形态」 | ⚠️ 与 `dual-host-benchmark.md` §19「**Phase 2 硬件卸载全链路贯通（Checksum/TSO Offload）**」的表述冲突。以源码为准：**校验和卸载是真的（`offload_rx_checksum=true` + `OL_RX_CSUM_OK`），TSO 是引擎侧 MSS 分段**。引用 §19 时不要把它当硬件 TSO 证据 |
| 3.5 | **`zlwebserver/src/protocol/tls/sm_crypto.zig` 是无人引用的 shim** | 12 行，`const core = @import("zlcore").impl.sm_crypto;` 后 re-export `Sm3/Sm4Gcm/MlKem768/...`；**zlwebserver 全仓 grep `sm_crypto` 除该文件自身外零命中**。真实现与消费者都在 zlcore：`zlcore/src/impl/tls/{sw_engine,tls_record,tls_handshake}.zig` 三处 `@import("sm_crypto.zig")` | 同目录的 `tls_record.zig`(10 行)/`tls_handshake.zig`(14 行) shim 确被 `tls_engine.zig`(557 行) 引用，属正常分层；只有 sm_crypto 是残骸。国密 SM2/SM3/SM4 + 后量子 ML-KEM 能力本身在 zlcore 侧是活的 |
| 3.6 | **zlquic native 引擎只覆盖 QUIC v1 的子集** | 默认 `-Dengine=native` 已可构建并作为主引擎；但只处理 QUIC v1，不支持 DATAGRAM（RFC 9221，且不宣告 `max_datagram_frame_size`）、0-RTT、QUIC v2/draft。hybrid（ngtcp2）作为可选回退 | [10](10-applications.md) §6、[zlquic 14-Protocol-Compliance](../../zlquic/docs/wiki/14-Protocol-Compliance.md) |
| 3.7 | **zlquic `src/lib.zig` 末尾的“已删除死模块”注释已滞后** | 注释仍写 `native_engine.zig` 不存在、实际引擎只有 ngtcp2；而 `engine/native/` 已是默认实现 | 以源码目录与 `build.zig` 为准，不要把该注释当作引擎现状 |
| 3.8 | **zlbench `transaction` 场景是原型** | `src/scenarios/transaction.zig`（会话级多步上下文串联），Roadmap 项，**不入门禁**（[12](12-zlbench-verification.md) §3） | |
| 3.9 | **HTTP/3 在压测侧不纳入硬门禁** | zlbench wiki [12 §1](../../zlbench/docs/wiki/12-known-limitations.md) 标 H3 为实验性；`curl_perf_gate.sh` 的 SLA 门禁面向 HTTP/1.1 目标 | H3 数据只能作为观测，不能作为回归依据 |
| 3.10 | **DoS 防护只覆盖 SYN；UDP/ICMP 限流零调用，两个字段无人读**（P2，其中能力清单部分为 P0 误导） | `zlink/src/core/dos_protection.zig` 头部列出「速率限制 / 连接超时 / 资源耗尽保护 / SYN Flood 防护」四项，但：`allowSyn` **真在热路径**（`core/tcp/engine_tcp.zig` L1835/L1841/L2257/L2383）；`allowUdp` L145 / `allowIcmp` L155 **全仓零调用点**；`max_connections_per_ip = 100`（L55）与 `enable_syn_cookie = true`（L51）**仅出现在定义行**（全仓 grep 无读取点） | 单 IP 连接数上限、SYN Cookie 开关、UDP/ICMP 速率都**不生效**；不能把“有 dos_protection 模块”读成“四维 DoS 防护已到位”（[17](17-security-boundaries.md) §6.2） |
| 3.11 | **DoS 阈值运维不可调**（P2） | `DosProtector.init(.{})` 用结构体默认值（`max_syn_per_sec=200_000`、`max_half_open_connections=1024`）；zlstack 侧 grep 得 **零个**这些字段名，也没有 `EngineConfig` 传递入口 | `ZLSTACK_*` 通用 env 覆盖只作用于 `zlstack/src/config.zig` 的 `Config` 字段（[15](15-operations-runbook.md) §6），所以半开阈值无法随机型/流量调；面临不匹配的 SYN 洪泛时只能重编译 |
| 3.12 | **`authenticatePeer` 注释与实现不一致**（P0 误导，安全面） | `zlstack/src/ipc/uds/server.zig` L119–150：文档注释写「仅允许同 UID 进程连接（**root 可连任意**）」，但函数体只比 `cred.uid != my_uid`，**无 `uid == 0` 例外分支** | 实现是**更严**的（root 连不上非 root daemon），不构成漏洞，但会误导接入方与排障者——“我是 root 为什么被拒”。同时该方法**只有数据面 accept 一个调用点**（L237），管理面未复用（[17](17-security-boundaries.md) §3–4） |
| 3.13 | **zlstack `Config` 里有 7 个字段只写不读**（P1） | 逐个 grep 后确认“只有定义与写入点、无读取点”的集合：`af_xdp_mode`（L275，仅 L1057 写）、`af_xdp_bind_try`（L262/仅 L1046）、`af_xdp_try_xsk`（L261/仅 L1045）、`af_xdp_poll_fd`（L264/仅 L1048）、`af_xdp_port`（L95/仅 L905）、`explicit_iface_ipv6`（L229/仅 L1018、L1311）、`rt_tcp_msl_ms`（L427：**setter 与 getter 都在**，L568 是 getter，但全仓零调用）；另有 `flow_ctrl_enabled`/`flow_ctrl_sample_interval_ms` **只存在于 toml 注释行**（L276/L278） | AF_XDP 的工作模式/bind 重试/是否试 xsk/轮询 fd 都**不可配**（只有默认值）；toml 里看着像可配项的注释会误导调优尝试。注意反面例子也记一笔：`explicit_iface_netmask` 曾在自动统计里被当成死字段，但它在 `load()` L1472/L1481 被自动探测门控**真读**——**确认死配置必须区分写入点与读取点**。字段去向全表与复现命令见 [20](20-configuration-wiring.md) §3 |
| 3.14 | **`worker_mode = "adaptive"` 当前等价于 `many_to_many`，三个自适应阈值无人消费**（P1） | `adaptive_low_load_qps`/`adaptive_high_load_qps`/`adaptive_sample_interval_ms`（`config.zig` L167/L169/L171，默认 10000/50000/100）由 `getWorkerConfig()` L478–480 复制进 `WorkerConfig`（`config/worker_config.zig` L55/L57/L59），此后**全仓无读取点**（含 toml、单测）；而 `worker_mode` 的 3 个消费点里 `.adaptive` 与 `.many_to_many` **走同一分支**：`runtime/core/runtime.zig` L189–193 两条 arm 都调 `driveQueueLocal`，`runtime/core/bootstrap.zig` L297/L334 是 `== .many_to_many or == .adaptive` 合并判断 | 按注释「below this, direct processing / above this, enable dispatch」（L166–171）设计的能力**没有阈值输入**：选 `adaptive` 不会得到分档行为，改这三个值也不会有任何效果。误导面还不小：受门禁保护的权威字段手册 `zlstack/docs/CONFIG_REFERENCE.md` L44–46 把它们列为可配项并给出 `ZLSTACK_ADAPTIVE_*` 变量名（阶段 9 只校默认值与 `src/config.zig` 一致，**不校有无消费者**）；自动生成的 `zlstack/.qoder/repowiki/…/运行时系统.md` L394 更是直接写「配置：worker_mode=adaptive；adaptive_low_load_qps…」当运行时机制讲。要声明模式语义差异，得先把阈值接到调度器 | 
| 3.15 | **错误码解码未做范围校验**（原 P1，**已于 2026-10-31 修复**，保留作回归基线） | 修前：ABI 规则允许新增错误码且值不复用（`zlstack-abi/src/error.zig` L7–8），而消费方用 `@enumFromInt(status)` 直接解码——`zlcore/src/backends/zlstack/ipc_client_conn.zig` L91、`direct_socket.zig` L115/L146；`Error` 是穷尽枚举（无 `_` 兜底）。修后：`std.enums.fromInt` + `orelse`（`ipc_client_conn.zig` L110、`direct_socket.zig` L122/L156） | 原后果：daemon/SDK 新增 `-13` 时，旧 zlcore 在 Debug/ReleaseSafe 下 **trap**、ReleaseFast 下是未定义值——这不是"优雅地报 UNKNOWN"。现统一降级为 `error.IpcUnknownStatus`（原值经 `lastUnknownIpcStatus()` 留存 + warn）或 `SendFailed`/`RecvFailed`；回归用例 `ipc_client_conn.zig` L138/L157、`direct_socket.zig` L284/L293（`cd zlcore && zig build test` → 161/161）。全链与三套词表见 [21](21-error-semantics.md) §4.2 |
| 3.16 | ~~错误码头文件与枚举之间无值一致性门禁~~ **已修复（2026-12-06）** | 清单生成 `zstack_abi_contract.h`；`contract_test.zig` 断言枚举/能力位/尺寸与生成常量一致；`ci_gate.sh` Stage 0 运行 `generate.py --check`，Stage 7 阻止契约字面量回潮 | 手改生成物或改一边漏另一边会被 CI 拒绝；`zig-out/` 仍是构建产物，但安装步骤会同时更新 `zstack_abi_contract.h` |
| 3.17 | **zlbench 控制面对外绑定在无令牌时只告警、不拒绝** | 2026-12-11 策略变更（`82c6ce1`）：`webui` 与 `agent` 绑定非回环地址且未设置 `ZLBENCH_API_TOKEN` 时打印 `[WARN]` 并继续启动；此前为 fail-closed | 暴露到不可信网络时 REST/RPC 无鉴权。必须显式设置 `ZLBENCH_API_TOKEN`，或只绑回环 |
| 3.18 | **zlwebserver HTTP/1.1 pipelining 只覆盖简单请求** | `appendPipelinedResponses` 仅在明文 H1、非 HTTP/2、非 TLS、无代理/Upgrade/body 且响应完整到达时合批；其余情况逐响应发送 | 该优化不代表通用 pipelining 支持；复杂请求仍需逐条处理 |

## 4. P2 缺口：工具链与验证覆盖

| # | 项 | 证据 | 影响面 |
|---|----|------|--------|
| 4.1 | **CI workflow 已补齐，但跨语言门禁仍依赖本机工具链** | 2026-12-11 实测 10 个代码仓均有 `.github/workflows/`（zlstack-abi 为 `abi-ci.yml`）。zlwebserver 新增 `scripts/ci_matrix.sh` 与 `scripts/http_interop_matrix.sh`；zlstack-sdk 的 C/Go/Node/Rust/Python 门禁仍依赖 cargo/go/node/cmake 等外部工具 | workflow 存在不等于所有绑定都在 CI 默认路径执行；跨语言回归仍需看各 workflow 的矩阵配置 |
| 4.2 | **`zlbench/plugins/` 只有文档没有代码** | `find zlbench/plugins -type f` → 仅 `envoy/ generic_http/ nginx/ zlstack/` 四个 `README.md` | "插件"当前只表示文档目录；对 zlstack 的四项观测实际全靠 `zlstack-cli` 视图读取，zlbench 不解析（[12](12-zlbench-verification.md) §8） |
| 4.3 | **H3 两端共用同一份 zlquic 代码 → 协议缺陷可能自我掩盖** | zlbench 的 H3 客户端**直接依赖** zlquic；zlwebserver 的 H3 服务端经 zlcore **间接使用**同一份 zlquic 实现（[12](12-zlbench-verification.md) §1、[10](10-applications.md) §6） | 补偿手段是第三方对照 `scripts/h3_interop_smoke.sh` + `h3_aioquic_server.py`（Python aioquic），但该脚本**需 Python 依赖、不入门禁** |
| 4.4 | **`USE_ZLBENCH=0` 时降级到 wrk，口径不可比** | `zlstack/scripts/run_6ip_*.sh` 模式：默认 `USE_ZLBENCH=1`，`sync_zlbench_to` 失败则 `USE_ZLBENCH=0` 回落 wrk | 同一脚本可能产出 zlbench 口径或 wrk 口径的数据，报告里若不记录实际引擎就无法横向比较 |
| 4.5 | ~~Python / Node 绑定是手工镜像的常量表~~ **已修复（2026-12-06）** | 四种绑定改为消费清单生成的 `*contract*` 常量文件；`generate.py --check` 防漂移 | 新增错误码/事件码自动同步 |
| 4.6 | **Go 绑定的库路径硬编码，无 env 旁路** | `zlstack-sdk/bindings/go` 内固定链接路径 | 与 §6.4 的"根目录脚本硬编码"同属一类：**受限/异构环境部署时最先出问题** |
| 4.7 | **SDK 未给 `-Dzlstack-lib-dir` 时 C 测试与示例直接 `addFail`** | `zlstack-sdk/build.zig` L113–120：`test-c`、`test-c-daemon`、`example-c` 变为失败步骤 | fail-closed 是正确取态，但意味着**默认 `zig build` 不覆盖 C 侧编译**，需显式传参 |
| 4.8 | **只有 zlink 仓带 fuzz + ASAN** | `zlink/build.zig` L55–272 提供 `test-fuzz-smoke`、`test-fuzz-corpus`、`fuzz-asan`；其余 8 仓无 fuzz 入口 | 协议引擎之外的模糊测试覆盖为零（[13](13-build-test-gates.md) §8） |
| 4.9 | **`zig fmt --check` 覆盖不完整** | 实测 `grep -rn "zig fmt"`：zlcore、zlquic 在 `ci_gate.sh` 内；zlink、zlbench、zlstack-cli、zldns 在 workflow 内；zlwebserver 仅在 `scripts/check_all.sh` 中；**zlstack / zlstack-abi / zlstack-sdk 三仓零命中** | 三仓的格式一致性靠人工；注意 `build.zig` 里的 `std.fmt.*`/`b.fmt()` 是格式化库函数，不属此类——`grep fmt` 不排除它们会得到假阳性 |

## 5. P3 口径：性能与基准数据的易误读点

| # | 项 | 证据 |
|---|----|------|
| 5.1 | **§24 多语言矩阵没有 `native` 对照组** | 违背 `dual-host-benchmark.md` §5 原则 2「所有 AF_XDP 性能数据应与 native 结果横向对比」；其中「Python 相比内核栈获得 **3~5 倍**性能跃升」属未实测推断（复现命令只有 `wrk → SUT`） |
| 5.2 | **权威文档章节编号有重复** | `grep -oE '^## [0-9]+' docs/dual-host-benchmark.md \| sort \| uniq -d` → `## 10`（L241 与 L272 两个 §10）。全文 25 个 H2、最大编号 24；只有 §21 标 `CURRENT` |
| 5.3 | **`test_rate_1000.sh` 头部阈值与代码不一致** | 注释声明 QPS ≥850 / Timeouts ≤15，代码是 `MIN_QPS=500` / `MAX_TIMEOUTS=35`（L151/L157），并在 L150 补了归因；注释未同步 |
| 5.4 | **同一脚本的 P99 断言是 fail-open** | `bc -l 2>/dev/null \|\| echo 0`——wrk 输出缺 P99 时表达式退化为 0，断言不触发即通过。共享库 `verify_qps_sample` 有硬校验，但该脚本未改用 gate_lib（[14](14-performance-baseline.md) §6） |
| 5.5 | **`baseline.json` 的档位序列是混合口径** | `levels` 中 5k/10k 的 `note` 写「1-App baseline」，20k/30k/50k 写「4-App」；而 `app_count` 顶层字段只有 `4`。「QPS 下降 >5% 判回归」是在跨 App 数序列上做的比较 |
| 5.6 | **RSS 漂移阈值两套数** | `scripts/baseline.json` `resource_drift_limits.rss_max_growth_pct = 40`；`docs/48H_STABILITY_SOAK_PLAN.md` §五红线为 `< 10%`。引用必须注明用哪套 |
| 5.7 | **SOAK 的 `TARGET` 项不能被读成已完成** | 文档头即声明「不代表已完成 48 小时实测」；第八节 TARGET 列表明确：不是持续满负载、drop/ring/metrics 尚未实现硬件差值与 TX/CQ/SHM 守恒裁决、`kill -9` 测试未证明持有过真实连接与 SHM 借出、只用单 `LOADGEN_IP`、TLS 协商版本与 `XDP_TOTAL` 仍缺原始证据、Prometheus 是每轮快照非连续时序 |
| 5.8 | **静态 test 声明数 ≠ 运行用例数** | 全生态 `^test "` 静态 **2,696** 条（10 仓 `src/`，另 29 个匿名块），而各仓 `zig build test` 的实际执行数受条件编译与 skip 影响。任何“测试数量”引用需说明口径（[13](13-build-test-gates.md) §4、[19](19-glossary.md) §3） |
| 5.9 | **发压端饱和时"上限未测到"** | §19 单 App 20k 档 `App CPU 100%（单核饱和）`→ 42,301 QPS 是单核算力天花板；判定能力在 `zlbench/src/stats/saturation.zig`（[12](12-zlbench-verification.md) §4） |
| 5.10 | **`cross-project-alignment.md` 在 `docs/` 与 `zldoc/` 双份存在** | `zldoc/cross-project-alignment.md` 是早期版本（三层架构边界），已被 [02-分层架构与依赖方向](02-architecture-and-dependencies.md) 替代；`docs/cross-project-alignment.md` 保留为历史参照。`zldoc/` 下的 `pressure_testing_methodology.md`、`regression-test-guide.md` 已删除，仅 `docs/` 保留权威版本（[18](18-doc-navigation.md) §5.4） |

## 6. P0/P1：运维与部署面的真实断链

| # | 项 | 级别 | 证据 | 后果 |
|---|----|------|------|------|
| 6.1 | **systemd 部署下 `zlstack-cli` 找不到管理 socket** | **P0** | daemon 默认 `DEFAULT_MGMT_PATH = "/var/run/zlstack-mgmt.sock"`（`zlstack/src/config.zig` L12，`zlstack.toml` L40 同值），而 unit 覆盖为 `ZLSTACK_MGMT_PATH=/run/zlstack/zlstack-mgmt.sock`；CLI 只自动连接 `/var/run/zlstack-mgmt.sock`（`contract.paths.mgmt`），**不含 unit 路径** | 值班照抄 `zlstack-cli top` 会报 daemon 不可达，误判为协议栈故障。必须 `-s /run/zlstack/zlstack-mgmt.sock`（[15](15-operations-runbook.md) §3.3、§5） |
| 6.2 | **unit 的驱动档位与基准口径不一致** | **P0** | `zlwebserver.service` 设 `ZLWEBSERVER_DRIVER=user`（`DecoupledSocketAdapter`），而源码默认是 `user-direct`（`zlwebserver/src/main.zig` L546–556），基准记录 §20 也按「4 App × user-direct 零锁直连」描述 | 用 unit 部署去复现 §19/§21 的数字必然对不上；两条路径的数据不可互相验证 |
| 6.3 | **`failover.sh --to-posix` 在 systemd 路径上失效** | **P1** | L106 `export ZLWEBSERVER_DRIVER=kernel` 后 L109 `systemctl restart zlwebserver`；systemd 用 unit 的 `Environment=ZLWEBSERVER_DRIVER=user`，**不继承 shell export**。只有走 `else` 分支（unit 未 enable 时 `nohup env ZLWEBSERVER_DRIVER=kernel`）才真正切换 | 不是静默失败：daemon 已停、App 仍以 user 档启动 → `check_port_ready` 30s 超时 → `exit 1`。但**"一键容灾"的宣称在启用 systemd 的机器上不成立**（[15](15-operations-runbook.md) §6） |
| 6.4 | **仓根脚本不受索引与门禁覆盖** | P1 | `zlstack.sh list --check` 只比对 `scripts/` 与 `tools/bench/`。仓根的 `zlstack/restart.sh`（`pkill -9` + 绝对路径 + 强制 `ZLSTACK_BACKEND=dpdk`）、`zlstack/kill_high_mem.sh`（**默认 20 GB 阈值、`kill -9`、无任何进程排除名单**）、`zlwebserver/{bench_af_xdp,bench_tap_vs_xdp,run_bench,start_webserver}.sh` 全在覆盖面外 | `kill_high_mem.sh` 与容量测试直接冲突：场景 A 门禁允许每连接 RSS ≤512 KB，131,072 连接的理论量级远超 20 GB → 会把 `zlstackd` 打死，且 `kill -9` 跳过 `TimeoutStopSec=30` 的优雅退出窗口 |
| 6.5 | **`zlwebserver/bench_af_xdp.sh` 依赖已删除的路径与错误的网卡角色** | **P0** | L19–20 `XDP_DIR="${REPO_ROOT}/../zlstack/test/xdp"`、`XDP_OBJ=".../xdp_port8080_redirect_kern.o"`——**`zlstack/test/xdp/` 不存在**（`dual-host-benchmark.md` §2 自己就记录了 `test/xdp/` 已从仓库移除）；L12 `IFACE="ens18"` **不可被 env 覆盖**（普通赋值），而 §20 记录 `ens18` 是 SUT 的**管理网卡**（192.168.2.149），数据面是 `ens16f1`；另硬编码 `ZLSTACK_IFACE_MAC=bc:24:11:98:88:30` | `bpftool prog loadall "$XDP_OBJ"` 必失败；若有人修好对象路径而不改网卡，就是**对管理网卡挂 XDP**。`check_hardcoded_nets.py` 只查 IP 字面量且在 zlstack 仓，管不到 zlwebserver |
| 6.6 | **`docs/INDEX.md`（状态 CURRENT）链向空目录** | P1 | §三「实施方案：`zlstack/plans/README.md`」，而 `zlstack/plans/` 是**空目录** | 根索引自称 CURRENT 却含死链；同类：§三 的子模块导航缺 **zlcore / zlstack-abi / zlbench** 三项（[18](18-doc-navigation.md)） |
| 6.7 | **crontab 模板写死绝对路径** | P2 | `scripts/zlstack-crontab`：`0 2 * * * /root/work1/z-link-net/zlstack/scripts/soak/nightly_cron.sh` | 换 checkout 位置就静默不跑；与 `check_hardcoded_nets.py` 的"必须可 env 覆盖"精神不一致（该门禁不查路径） |
| 6.8 | **TLS 私钥随仓库分发，且无“未替换”检测** | **P0**（凭据管理） | `git -C zlwebserver ls-files -s certs/` → `certs/server.crt` + `certs/server.key`（均 100644）；`git check-ignore certs/server.key` **无输出**（未被忽略）；文件头 `-----BEGIN PRIVATE KEY-----`；`zlwebserver.toml` L45–46 直接引用；入库提交 `347f5c9` | 是自签测试证书（`CN=192.168.2.148`，2026-09-18→2027-09-18），**不是生产密钥泄露**；但按仓直起的实例默认带可预测凭据，且 `CN` 泄露内网拓扑。`PrivateTmp` 未开（unit 明文列出该取舍，[15](15-operations-runbook.md) §2.1）使 `/tmp` 对外可见，CLI 的 `/tmp` 兼容候选已删除（[17](17-security-boundaries.md) §4/§7） |
| 6.9 | **管理面 UDS 无对端鉴权、无权限分级** | P2（设计取态，但需知道） | `zlstack/src/observability/mgmt_server.zig`（1,190 行）内 `grep -cE 'PEERCRED\|getuid\|chmod\|token'` → **0**；`runServer()` 直接 `os_compat.net.listenUnix(cfg.mgmt_path)`。护栏只有 `RuntimeDirectoryMode=0750` + `User=zlstack`；而数据面的 `authenticatePeer` **未被复用**（唯一调用点 `ipc/uds/server.zig` L237）。另 CLI 的 `/tmp/zlstack.sock` 兼容候选已删除，unit 仍不开 `PrivateTmp` | 拿到 `zlstack` 属主身份的进程可执行**全部 24 个 CLI 子命令**（含 `log set-level`、`mirror`、`dump-parse`），无 RBAC、无二次确认；监控采集器与运维账号共享同一信任级。Prometheus TCP 默认仅绑 `127.0.0.1`（`config.zig` L101/L104/L106）是目前唯一的边界隔离。展开见 [17](17-security-boundaries.md) §2/§4 |

## 7. 平台与并发边界

| # | 边界 | 证据 | 影响 |
|---|------|------|------|
| 7.1 | **内核版本要求有三档，不是一个数** | README 写 **5.4+**；`ring_init.zig` 的 UMEM 扩展字段路径需 **5.11+**；`main.zig` L520/L1434 的组合特性标注 **6.14+**。**三档含义不同**，低内核不是"不能跑"而是"特性降级"（[07b](07b-backend-selection.md) §3） | 低内核上部分特性不可用；升级/降级判定需按档位而非单一版本号 |
| 7.2 | **`XDP_UMEM_REG` 必须全局串行化** | `zlstack/src/backend/af_xdp/umem.zig` L6–8 原文：多线程同时 `setsockopt(XDP_UMEM_REG)` 会「导致内核侧资源竞争，表现为某些线程在 setsockopt 调用中**永久阻塞**」，故用全局自旋锁保护 | 启动期并发注册是内核态竞态，不是应用可优化项；任何新增 UMEM 注册路径必须走同一把锁 |
| 7.3 | **`zc_policy=require` 会拒绝回落** | AF_XDP 零拷贝策略三档，`require` 档 fail-closed 拒绝 `XDP_COPY` 回落（[07b](07b-backend-selection.md) §4）；unit 也不做任何自动回落（[15](15-operations-runbook.md) §2.1） | 生产上"起不来"是期望行为，不能改成"能起来就行" |
| 7.4 | **TAP 后端是内存环模拟，不是真 TAP 设备** | [07](07-backend-drivers.md) §6；根与 zlstack 的默认后端都是 `tap` | `zig build` 默认跑通 ≠ 触过真实网卡；性能与丢包数据对 TAP 无意义 |
| 7.5 | **跨节点分位数是加权近似** | zlbench wiki [12 §4](../../zlbench/docs/wiki/12-known-limitations.md)：集群聚合 P99 非精确全局分位 | 多机容量结论要留裕度 |
| 7.6 | **早期"10 并发 timeout"分析已归档** | `docs/af-xdp-concurrency-timeout-analysis.md` 状态 **HISTORICAL (2026-05)**，头部声明「涉及的 completion 闭包问题已在后续架构中彻底解决」 | 该文档不能作为当前并发缺陷的证据 |
| 7.7 | **`code-issues-report.md` 同样是历史件** | `docs/INDEX.md` §二标 **HISTORICAL**，并逐条指路：TIME_WAIT/MSL/OOO 问题「已在后续版本中全部修复」 | 但其中记录的失败现象（如空指针、整数溢出类）已无对应现网证据，不可作为现状引用 |

## 8. 协议与卸载能力覆盖矩阵（源码裁决版）

> 用途：**别把"生态里有这个名词"当成"这条链路已通"**。每格都指向源码或本 wiki 页。

| 能力 | zlink（引擎） | zlstack（数据面） | zlcore | zlwebserver | zlquic | zlbench（发压） | 状态注 |
|------|---------------|-------------------|--------|-------------|--------|-----------------|--------|
| TCP（含 SACK） | ✅ `core/tcp/*`，`tcp_enable_sack` 默认 `true`（config L372） | ✅ 引擎注入 | 门面 | 消费 | — | ✅ | `tcp_init_cwnd_segments=10`、`tcp_rcv_wscale=7`、`tcp_enable_nagle=false`、`tcp_enable_delayed_ack=true`、`tcp_max_retrans=5` |
| 拥塞控制 | 注入式 `CongestionControl` traits，`AlgorithmId = noop/newreno/bbr/bbr2/cubic/custom`；实现 `src/l4/tcp/cc_cubic.zig`、`src/cc/{bbr,bbr2,estimator,pacer}` | 配置 `tcp_congestion_control` **默认 `.bbr`**，可选 `bbr`/`bbr2`/`cubic`/`newreno`/`noop`（已支持 RFC 8312 CUBIC，env/TOML 大小写不敏感匹配） | — | — | — | — | ✅ 已全面支持 BBRv1、BBRv2、CUBIC、NewReno 与 Noop |
| UDP | ✅ `l4/udp` | ✅ `ShmUdpDesc`/`udp_sub_ring_offset`（abi `ipc.zig` L162、`event.zig` `udp_recv_ready=7`、`ipc.IpcMsgType.bind_udp_port=10`） | ✅ `poolUdpRxPop*`（`backends/zlstack/shm.zig` L819/910/938） | 端口面 | ✅ 承载 | ✅ `run_6ip_udp_bench.sh` | **`docs/p1-*.md` §6 的 4 个 Task 复选框仍是 `- [ ]`，但代码已落地**——文档滞后于实现（[18](18-doc-navigation.md) §4） |
| TLS 1.3 | — | Inline TLS 卸载**未接线但显式 NOT_SUPPORTED**（§2.1） | ✅ `impl/tls/{sw_engine,tls_record,tls_handshake}` | ✅ `protocol/tls/tls_engine.zig` 557 行，注释「纯 Zig TLS 1.3 终止引擎 — 替代 OpenSSL 依赖」 | 复用 zlcore crypto provider | ✅ | 无 OpenSSL 依赖是**已达成**事实 |
| 国密 SM2/SM3/SM4 + ML-KEM | — | — | ✅ `impl/tls/sm_crypto.zig`（3 处消费者） | shim 未被引用（§3.5） | — | — | 能力在 zlcore，不在 zlwebserver |
| HTTP/1.1 | — | — | ✅ | ✅ `protocol/http1` | — | ✅ 连接池 + Pipeline | 权威基准口径（§19/§20/§23） |
| HTTP/2（h2c 与 +TLS） | — | — | ✅ | ✅ `protocol/http2` + 自研 HPACK | — | ✅ 自研 HPACK（动态表 + 霍夫曼） | 对标 `h2load` |
| HTTP/3 + QPACK | — | UDP 通道已通 | ✅ | ✅ `protocol/http3`（`-Dhttp3`，默认 `true`） | ✅ **默认 native（纯 Zig）**；hybrid（ngtcp2）可选；仅 QUIC v1，无 DATAGRAM/0-RTT（§3.6） | ✅ 自研 QPACK | **实验性，不入门禁**（§3.9）；两端共用 zlquic 有自我掩盖风险（§4.3） |
| WebSocket / gRPC | — | — | — | ✅ | — | ✅ `websocket.zig` + `protobuf.zig`（5 字节 Envelope） | 覆盖非 HTTP SUT 类型 |
| Checksum 卸载 | `OL_RX_CSUM_OK/OL_TX_CSUM/OL_TX_TCP_CSUM` 标志 | ✅ `offload_rx_checksum=true`（必须与 `disable_checksum` 配套，TOML L211–212 说明"为 false 时正常包被误判 checksum_fail 丢弃"）；TX 侧三项默认 `false` | — | — | — | — | 真实硬件卸载 |
| TSO / GRO | `OL_TX_TSO`；**软件 GSO 分段**（`session/types.zig` `tcp_tso_sends/segments` 统计） | TSO 无硬件通道（§3.4）；GRO 两阶段（A 硬件 `rx-gro-hw` / B 栈内软聚合），`offload_rx_gro` 默认 `false`（§3.2） | — | — | — | — | ⚠️ "硬件卸载"表述需精确到具体项 |
| IPv6 / 双栈 | ✅ | ✅ `verify_ipv6_dualstack.sh` | ✅ | ✅ | ✅ | ✅ `proto/address.zig` 支持 `[::1]` | [08](08-zlink-engine-integration.md) §7 |
| XDP 零拷贝 / UMEM 借出 | — | ✅ AF_XDP；DPDK 无借出通道（§2.6） | ✅ 零拷贝视图 | ✅ `user-direct` | — | — | [05](05-shared-memory-dataplane.md) |
| 运行时调参（`zstack_set_max_connections` / `set_close_timeout`） | 参数只在建引擎时一次性映射 | ❗ 写入原子但 **getter 零调用** | — | 另有 34 个 `ZLWEBSERVER_*` env 名（**启动期生效**，非运行时） | 无 env 入口 | 用 `--set` 热改自身参数 | ❗ **两端各断一次**且返回旧值看似成功（[20](20-configuration-wiring.md) §4） |
| 对端地址透传（WAF / 限流 / 审计的基础能力） | 引擎侧知道五元组 | 需 daemon 供数，**ABI v2 未落地**（§2.10） | ❗ 双后端分叉：posix 真值 / zlstack 恒 `null` | 依赖它，因此**在 zlstack 后端上黑名单无效** | H3 走 UDP 路径，**已带源** | — | ❗ 同一个应用换后端就丢属性：这是本表唯一“某一列可为 null”的行 |
| DPDK 原生 PMD | — | ✅ §23 实测（`net_ixgbe` + `vfio-pci`） | — | — | — | — | 晚于 AF_XDP 一轮，`BackendOps` 少 2 槽（§2.5） |

## 9. 各仓自有负面清单（本页不重复）

| 仓 | 清单位置 |
|----|----------|
| zlbench | [docs/wiki/12-known-limitations.md](../../zlbench/docs/wiki/12-known-limitations.md)（含 H3 实验性、集群分位数近似、"运行时零脚本依赖 ≠ 仓库无脚本"的口径澄清） |
| zlink | `docs/wiki/`（构建与测试口径 §5 的 `tail` 假象记录） |
| zlstack-cli | `docs/wiki/`（17 页） |
| zlwebserver | `docs/wiki/`（含 `11-testing-validation.md`） |
| zlstack | `docs/wiki/` + `docs/ARCHITECTURE.md` + `docs/CONFIG_ROOT_CAUSE.md` |

完整文档地图见 [18-文档地图与导航](18-doc-navigation.md)。

## 10. 如果只能修五条（按"误导成本"排序）

1. **§6.8**：`git rm --cached certs/server.key` + `.gitignore` 补 `certs/*.key` + 启动时检测“默认 key 未替换”则拒绝起 TLS。
   这是本页**唯一带真实凭据后果**且**修改成本最低**的一条。
2. **§2.10**：至少在文档与 `[firewall]` 配置项上加硬提示——“zlstack 后端下黑名单不生效”。
   完整修复要动 ABI（四仓联动、排期靠后），但**误导可以先终止**。
3. **§6.1 + §6.2**：把 CLI 候选路径加上 `/run/zlstack/zlstack-mgmt.sock`，并在 unit 或文档里统一 `ZLWEBSERVER_DRIVER` 档位——
   这两条直接决定"值班时看到的数字是不是被测的那套"。
4. **§2.7**：SDK `Set_*` 已收口（2026-12-06）；后续只需在 v2 决定是否为 daemon-owned 参数增加真实控制面消息。
5. **§3.12 + §3.10**：删掉 `authenticatePeer` 注释里的“root 可连任意”（实现更严，注释反而鼓励放松预期）；
   把 `dos_protection.zig` 头部能力清单改成与调用点对齐（只写 SYN），或直接接上 `allowUdp`/`allowIcmp`。

> 未列入的 §6.3（`failover.sh` 在 systemd 下断链）同样值得修，但它的失效是**显式报错 + exit 1**，
> 不会被误读为成功，所以排在“静默骗人”的四条之后。

## 相关页面

> 下面括号内的 § 均为**本页条目编号**，指该条目在目标页有展开背景。

- [07-驱动层统一抽象](07-backend-drivers.md) / [07b-后端对比与选型](07b-backend-selection.md)（本页 §2.2–§2.6 的技术背景）
- [11-接入工具链：SDK 与 CLI](11-sdk-and-cli-toolchain.md)（§2.7、§4.5–§4.7）
- [12-压测与验证体系](12-zlbench-verification.md)（§3.8、§4.2–§4.4）
- [13-构建系统与测试门禁](13-build-test-gates.md)（§4.1、§4.8）
- [14-性能基准与解读原则](14-performance-baseline.md)（§5.1–§5.7）
- [15-运维 Runbook](15-operations-runbook.md)（§6 全部条目的操作上下文）
- [17-安全边界与信任模型](17-security-boundaries.md)（§2.10、§3.10–§3.12、§6.8–§6.9 的安全侧展开）
- [18-文档地图与导航](18-doc-navigation.md)（§5.10、§6.6、§9）
- [20-配置项接线全表](20-configuration-wiring.md)（§3.13 与 §2.7 的完整字段去向与链路坐标）

## 编写依据

- 断层项：`zlstack/src/abi`+`zlstack-abi/src/ipc.zig`（msg type 15 / `bind_udp_port=10`）、
  `zlstack/src/backend/{bootstrap.zig L138,trait.zig L40–69,dpdk/main.zig L383–395,af_xdp/main.zig L1724–1738}`、
  `zlstack-sdk/src/client.zig` L387–430、L1040–1085 + `grep -n config_intent` 结果、
  `zlcore/src/traits/socket.zig` L23、`zlquic/build.zig` L36、`zlquic/src/lib.zig` L35–39。
- 默认值与误导：`zlstack/src/config.zig` L175–182、L352–358、L365–375、L1104–1110、L1176–1262；
  `zlstack/zlstack.toml` L210–230；`zlink/src/core/engine_session_api.zig` L720–729、`zlink/src/mem/buffer.zig` L159/305、
  `zlink/src/core/traits.zig` L18–25、`zlink/src/session/types.zig` L281–283；
  `zlwebserver/src/protocol/tls/*`（12/557/14/10 行）与 `grep -rn sm_crypto` 结果、`zlcore/src/impl/tls/`。
- 覆盖缺口：`ls zlstack-sdk/.github/workflows`（不存在）、`ls zlwebserver/.github/workflows`（不存在）、
  `find zlbench/plugins -type f`（4 个 README）、`zlbench/build.zig` L172–177、`zlbench/scripts/h3_*`、
  `zlstack-sdk/bindings/{python,nodejs,go}`、`zlstack/scripts/run_6ip_*.sh` 的 `USE_ZLBENCH` 分支。
- 基准口径：`zlstack/docs/dual-host-benchmark.md` §5、§19、§20 注、`grep -oE '^## [0-9]+' | sort | uniq -d`、
  `zlstack/scripts/{test_rate_1000.sh L1–16,L150–167,benchmark_multi_app.sh L14–43,baseline.json,48H_STABILITY_SOAK_PLAN.md}`。
- 运维断链：`zlstack/src/config.zig` L12、`zlstack/zlstack.toml` L40、`zlstack/scripts/{zlstack.service,zlwebserver.service,failover.sh L64–135,zlstack-crontab}`、
  `zlstack-cli/src/main.zig` L21–31、`zlwebserver/src/main.zig` L546–556、`zlstack/plans/`（空）、
  `docs/INDEX.md` §三、`zlwebserver/bench_af_xdp.sh` L12–20、`zlstack/kill_high_mem.sh` L1–40、`zlstack/test/`（无 `xdp/`）。
- 安全侧新增条目：`zlcore/src/backends/zlstack/socket.zig` L52–58（`peerAddr` 一期桩）、
  `zlcore/src/impl/posix/socket.zig` L463–471、`zlwebserver/src/filter/firewall.zig` L84–97、
  `zlwebserver/src/core/config.zig` L89–110（guard/firewall 默认 `enabled=false`）、`zlwebserver/src/filter/guard.zig` L1–26、
  `zlink/src/core/dos_protection.zig` L14–55/L122–159 与 `engine_tcp.zig` L1835–1841/L2257/L2383（消费点）、
  全仓 `grep allowUdp|allowIcmp|max_connections_per_ip|enable_syn_cookie`（仅定义行），
  `zlstack/src/ipc/uds/server.zig` L119–150/L237，`git -C zlwebserver ls-files -s certs/` + `check-ignore`（无输出）+ `openssl x509`。
- 平台边界：`zlstack/src/backend/af_xdp/{umem.zig L6–8,ring_init.zig,main.zig L520,L1434}`、
  `docs/{af-xdp-concurrency-timeout-analysis.md,code-issues-report.md}` 状态标记与 `docs/INDEX.md` §二。
