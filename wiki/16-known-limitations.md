# 16 生态级已知限制与负面清单

> **文档状态：CURRENT（2026-12-31 源码核查；覆盖 Shard-Direct 唯一数据面、pull-only RX、TLS 发送滞留与 12-27 之后变更）**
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
| 2.2 | ~~**P2 统一驱动 `NicQueueEngine(DriverImpl)` 未进生产**~~ **已退役（2026-12-21）** | 已退役 | 无任何生产消费者（仅 `unified_driver_test.zig` 实例化）；已删除 `backend/engine.zig`、`af_xdp/engine_driver.zig`、`dpdk/engine_driver.zig`、`backend/unified_driver_test.zig` 及 `trait.zig`/`lib.zig`/`dpdk/main.zig` 的导出，运行期统一走现有 vtable 后端选择 | 消除悬挂抽象；新后端接入以现有 `BackendOps` vtable 为准，不再维护第二套单态化入口。回归：上述文件不得重新出现 |
| 2.3 | **`tier3_af_xdp_generic` 是预留档位** | P2 | 枚举已定义，但**硬件适配矩阵中无任何驱动映射到它**（[07](07-backend-drivers.md) §3） | Generic/SKB 模式的兼容性承诺尚无落点 |
| 2.4 | **DPDK `rte_eth` 硬件路径此前长期标"待验证"** | P2→部分闭环 | README 定性「已实现（af_packet vdev），`rte_eth` 硬件路径待验证」；§23（2026-10-28）已给出原生 PMD 双机实测与三处根因修复（[07b](07b-backend-selection.md) §6.2） | 结论已从"未验证"变为"已实测但仍晚于 AF_XDP 一轮"；两表不可混读 |
| 2.5 | **DPDK 后端 `BackendOps` 少两个槽位** | P2 | trait 定义 13 个槽位；`af_xdp.ops` 14 项、`dpdk.ops` 11 项，缺 `flushTxKick` 与 `processCompletions`（[07](07-backend-drivers.md)、[13](13-build-test-gates.md) §相关） | 依赖这两个能力的路径在 DPDK 下不可用；`processCompletions` 的作用是"防止 TX completion 堆积导致系统挂死" |
| 2.6 | **DPDK 模式没有 UMEM 零拷贝借出通道** | P2 | `register.zig:configureAppLendRing` 曾盲目初始化 UMEM 借出栈导致 DPDK `error.BadFd`；现以注入配置 `/ af_xdp` 后端守卫关闭该通道（§23 修复记录） | SDK 的零拷贝借用 API 在 DPDK 后端下不成立；应用需按后端分档（[05](05-shared-memory-dataplane.md)） |
| 2.7 | **SDK `Set_*` 语义已收口（2026-12-06）** | **已修复** | `zlstack-sdk/src/client.zig`：`set_log_level`/`set_logger`/`set_cpu_affinity`/`set_poll_timeout` 在 SDK 内真实生效；`set_max_connections`/`set_close_timeout` 返回 `ZLSTACK_CONFIG_NOT_SUPPORTED`（`0xFFFFFFFF`）；`set_numa_node` 返回 `NOT_SUPPORTED`。daemon/embedded provider 的调参链路仍按 [20](20-configuration-wiring.md) §4 分层理解 | SDK 不再伪造“配置成功”；daemon-owned 参数继续以 `zlstack.toml` 为准 |
| 2.8 | **`peerAddr` 被刻意排除在 `isSocketApi` 最小契约外** | P2 | `zlcore/src/traits/socket.zig` L23 注释：「`peerAddr` 是后端的『可选能力方法』，不纳入 isSocketApi 最小契约」（23 项不含它） | 依赖对端 IP 的 WAF/限流逻辑在双后端下行为不一致（[09](09-zlcore-dual-backend.md) §3） |
| 2.9 | **zlstack 未注入定制 `Platform`** | P2 | zlink 提供 `random`/`get_time_ns`/`log` 默认实现（`getrandom(2)`、`clock_gettime(MONOTONIC)` 走 vDSO、`std.debug.print` 到 stderr），注释明写「生产环境应通过 Platform 接口注入自定义实现」，而 **zlstack 未注入**（[08](08-zlink-engine-integration.md) §相关）。对比：拥塞控制是真注入的 | 引擎日志与随机源/时钟无法接入宿主体系；当前不构成缺陷，构成的是可观测性缺口 |
| 2.10 | ~~**WAF 对端地址透传未落地：默认配置下 IP 黑名单在零拷贝后端不按 IP 生效**~~ **已修复（2026-12-21，IPv4+IPv6 + generation）** | 已修复 | 四仓 Stage 2/3 落地：`zlstack-abi` 扩 `MAX_IPC_RECORD_BYTES=4096`、能力位 bit36 `NEG_CAP_PEER_PASSTHROUGH_V2`，`AcceptConnResp`/`AcceptBatchResp` 追加 `peer_ip4/peer_ip6/peer_port/peer_family/generation`（旧 daemon 响应按 legacy 长度兼容，旧 client 走 legacy 响应）；`zlstack` daemon 在 accept 响应与控制环 `AppAcceptEntry` 填充 IPv4/IPv6/端口/generation；`zlcore` 以 ABI>=3 请求能力、缓存到 `Connection.peer` 并由 `peerAddr()` 返回；`zlwebserver` firewall/guard 真实按 IP 生效 | 旧 daemon 未协商时仍 `peer_known=false` 走 `unknown_peer` 策略并打印 `[WARN]`；旧 daemon + 新 client 兼容降级不误杀。展开见 [17](17-security-boundaries.md) §8 |
| 2.11 | ~~**`udp_ownership` sidecar 无上层消费者，已降级 deprecated（Step 1/2）**~~ **已退役（2026-12-21，Step 2 完成；2026-12-27 能力位/消息号重分配）** | 已退役 | 无消费者（zlwebserver/zldns/zlbench 均未使用）；先默认关闭能力位与映射（Step 1），随后彻底删除：`zlstack-abi/src/udp_ownership.zig`、旧 IPC 消息 18/19 与能力位 bit34/35、`zlstack` 侧状态机、`zlcore` 侧所有权路径；`generate.py` 重新生成契约头/绑定并更新 `registration_compat.py`。**2026-12-27 起**：bit34 为 `NEG_CAP_WORKER_RX_EFD`、bit35 为 `NEG_CAP_SHARD_DIRECT`、消息值 18 复用为 `shard_direct_attach`（19 空缺） | sidecar 彻底移除；`udp_lease` 仍保留本地租约/隔离语义，但不再携带代际 sidecar 协议。回归：上述已删除符号不得重新出现 |
| 2.12 | ~~**`zlstack` peer passthrough 仅覆盖 IPv4，IPv6 连接仍为身份未知**~~ **已修复（2026-12-21）** | 已修复 | `zlink` 新增 `getPeerAddr`（family/ip4/ip6/port）；`zlstack` AcceptConnResp/AcceptBatchResp/控制环与 `zlcore` 缓存均支持 `peer_family=10` + `peer_ip6`（batch `peer_ip6[64][16]`，记录上限扩至 4096，v2 批次 2504B）；旧 daemon 响应仍按 legacy 长度兼容 | IPv6/旧 daemon 之外的连接均按真实来源执行 WAF；旧 daemon 仍按 `unknown_peer` 策略 |
| 2.13 | **Shard-Direct 成为唯一数据面，旧配置项与旧 ABI 客户端被硬拒绝**（2026-12-31 生效） | P2（迁移破坏面） | `zlstack` 删除 `shard_direct_enabled` / `lent_async_tx` 配置项（`Config` 276 字段）、`tx_drain*.zig` / `lent_async_lane.zig`；`registerAppTransaction` 要求 `requested_abi_version >= 5`（否则 `NOT_SUPPORTED`）；`zlcore` `initRuntime` 在 daemon 未回置 `NEG_CAP_SHARD_DIRECT` 时返回 `NotSupported`（`legacy data path has been removed`）。契约见 ABI `shard_direct_layout_version=1`、IPC 18 | 旧 daemon 与新 app、新 daemon 与旧 app 均不能混配；必须同批升级并重新 attach region。旧的 `shard_direct_enabled`/`ZLSTACK_SHARD_DIRECT` 配置不再被识别（未知键非严格模式告警） |
| 2.14 | **Shard-Direct 直接唤醒判定疑似读写不同睡眠字段**（待验证/待修复） | P1（待验证） | `zlcore/src/backends/zlstack/shard_direct_tx.zig` `wakeShardIfSleeping` 读取 `ShmPoolHeader.flags` 的 per-worker 睡眠位（`ShmWakeFlags.appWorkerSleepingBit`），而 v7 `zlcore/src/backends/zlstack/shm.zig` `markAppSleepingWorker` 仅写 `app_sleep_slots`（ABI 注释亦声明 flags 旧 per-worker 位仅保留兼容、不再写入）；生产代码未见写入该 flags 位（测试通过手工置位覆盖） | 若 worker 进入睡眠槽而 flags 位为 0，`wakeShardIfSleeping` 会直接返回，可能依赖消费者自身轮询/其他唤醒路径；在修复并完成端到端休眠唤醒测试前，不应把 Shard-Direct 直接唤醒当作已闭环能力。修复方向：读取 `appSleepingFor(header, target_worker)` 或同步维护一致位 |
| 2.15 | **Shard-Direct 路由快照/通用原语仍未接入生产** | P2 | `zlstack/src/io/shard_direct_route.zig`（RouteStore 快照/epoch）与 `zlstack/src/io/shard_direct_primitives.zig`（通用 SPSC/credit）头部标注“预实现/尚未接入生产数据路径”，生产路由仍使用既有注册表与 lane 控制块 | 新增调度/路由特性不要引用这两个模块作为“已生效”证据；其单测仅覆盖预实现语义 |
| 2.16 | **zlcore 独立 `sw_engine` 未接入 mTLS 校验与 SNI 证书选择（zlwebserver 已接入）** | P2（范围限定） | zlcore 提供 `tls_sni`/`tls_client_auth` 原语；zlwebserver TLS 引擎已调用 `verifyClientAuthAndFinished`（`zlwebserver/src/protocol/tls/tls_engine_handshake.zig` L355）并按 `conn.keys.sni` 选证书（L303），QUIC 握手有 `verifyClientAuthFlight`。但 zlcore `src/impl/tls/sw_engine.zig` 的 `SoftwareServerConn` 仅调用 `verifyClientFinished`，未接 mTLS/SNI 选择 | 使用 zlcore 内置 `sw_engine` 服务端时不能视为端到端 mTLS/SNI 虚拟主机已支持；zlwebserver 的 TCP/TLS 与 HTTP/3 mTLS/SNI 已可用（见 zlwebserver 08） |

## 3. P2 缺口：默认关闭项与配置误导

> 口径澄清：这里的“没接线”**不等于**“字段没人读”。若按「任意 `.<字段>` 成员访问」扫全仓，每个字段
> 至少在 `config.zig` 自己的 TOML/env 映射里被访问一次（如 `cfg.adaptive_low_load_qps = v`），
> 那种统计**恒得“全部都读了”**、没有信息量。有信息量的口径是**分层看它走到了哪**
> （入口 → 解析 → 传递 → 消费）：2026-12-31 `CONFIG_REFERENCE.md` 为 276 个字段（2026-12-11 曾为 177）；上一版 2026-10-31 的全量人工复核中
> **24 个在 `config.zig`/单测之外零消费者**（172 字段基线），
> 其中当时 7 个连一个读取点都没有（只有定义与写入）——2026-12-20 已删除 6 个并更正 2 处误记（§3.13）。分布与复现命令见 [20](20-configuration-wiring.md) §3、§5。
> 真缺口集中在三层：**env 指向的东西不在 `Config` 里**（`ZLSTACK_ENABLE_HUGEPAGE` 没有对应字段；zlink 的
> `max_syn_per_sec`/`max_half_open_connections` 也不属于 zlstack 的 `Config`，所以 `ZLSTACK_*` 碰不到它们）、
> **传到了结构体却没人读**（`adaptive_*` 三字段已于 2026-12-20 移除，§3.14；`allowUdp`/`allowIcmp` 在引擎里零调用）、
> **读到了原子也没人取值**（`rtMaxTcpConn`/`rtTcpMslMs` 见 §2.7）。
> 注意前者不是“没做 env 机制”：`applyEnvFieldOverrides`（L1289）用 `inline for std.meta.fields(Config)`
> 自动覆盖**所有** `Config` 字段（含 `[]const u8`，故 `ZLSTACK_MGMT_PATH` 是生效的），详见 [15](15-operations-runbook.md) §6。

| # | 项 | 证据 | 备注 |
|---|----|------|------|
| 3.1 | **压力感知再均衡默认全关** | `zlstack/src/config.zig` L175/L179/L182：`pressure_aware_rebalance = false`、`pressure_aware_production_enable = false`、`pressure_aware_health_window_ms = 1000`；且 **`zlstack.toml` 里没有这三个键**（只能靠 env `ZLSTACK_PRESSURE_AWARE_*` 或手工补 toml） | 相关能力存在但不在默认路径上，压测数据不能归因于它 |
| 3.2 | **`offload_rx_gro` 默认关闭**（阶段 A/B 统一开关） | `config.zig` L358 = `false`；`zlstack.toml` L230 亦 `false`，注释要求「经 A/B 达标后开启」，并需事先 `ethtool -K <iface> rx-gro-hw on rx-checksum on`（能力探测见 `zlstack_doctor.sh`） | 未开启时 RX 大段聚合不生效 |
| 3.3 | **`zlstack.toml` 三个 offload 注释与值矛盾** | L214/216/218 的说明都写「(默认 true)」，而实际赋值 `offload_tx_ip_checksum = false`、`offload_tx_tcp_checksum = false`、`offload_tx_udp_checksum = false`；`Config` 默认值同为 `false` | 注释错、值对。`gen_config_reference.py --check`（ci_gate 阶段 9）只校验 `CONFIG_REFERENCE.md` 与 `src/config.zig` 一致性，**覆盖不到 toml 注释** |
| 3.4 | **AF_XDP 上 TSO 是软件分段，不是硬件卸载** | `zlstack.toml` L221–224 原文：「用户态 TSO（软件 GSO 分段）。AF_XDP xdp_desc 无 gso_size/TSO 元数据通道（ixgbe 无 XDP TX TSO），无法直通硬件」；`zlink/src/core/engine_session_api.zig` L725–727 同样写明「软件分段是本数据平面的唯一 TSO 形态」 | ⚠️ 与历史 `dual-host-benchmark.md` §19（当前工作树缺失）「**Phase 2 硬件卸载全链路贯通（Checksum/TSO Offload）**」的表述冲突。以源码为准：**校验和卸载是真的（`offload_rx_checksum=true` + `OL_RX_CSUM_OK`），TSO 是引擎侧 MSS 分段**。引用 §19 时不要把它当硬件 TSO 证据 |
| 3.5 | **`zlwebserver/src/protocol/tls/sm_crypto.zig` 是无人引用的 shim** | 12 行，`const core = @import("zlcore").impl.sm_crypto;` 后 re-export `Sm3/Sm4Gcm/MlKem768/...`；**zlwebserver 全仓 grep `sm_crypto` 除该文件自身外零命中**。真实现与消费者都在 zlcore：`zlcore/src/impl/tls/{sw_engine,tls_record,tls_handshake}.zig` 三处 `@import("sm_crypto.zig")` | 同目录的 `tls_record.zig`(10 行)/`tls_handshake.zig`(14 行) shim 确被 `tls_engine.zig`(557 行) 引用，属正常分层；只有 sm_crypto 是残骸。国密 SM2/SM3/SM4 + 后量子 ML-KEM 能力本身在 zlcore 侧是活的 |
| 3.6 | **zlquic native 引擎只覆盖 QUIC v1 的子集** | 默认 `-Dengine=native` 已可构建并作为主引擎；只处理 QUIC v1，不支持 DATAGRAM（RFC 9221，且不宣告 `max_datagram_frame_size`）、QUIC v2/draft；0-RTT 已有服务端/客户端实现（单次票据防重放）。hybrid（ngtcp2）作为可选回退 | [10](10-applications.md) §6、[zlquic 14-Protocol-Compliance](../../zlquic/docs/wiki/14-Protocol-Compliance.md) |
| 3.7 | **zlquic `src/lib.zig` 末尾的“已删除死模块”注释已滞后** | 注释仍写 `native_engine.zig` 不存在、实际引擎只有 ngtcp2；而 `engine/native/` 已是默认实现 | 以源码目录与 `build.zig` 为准，不要把该注释当作引擎现状 |
| 3.8 | **zlbench `transaction` 场景是原型** | `src/scenarios/transaction.zig`（会话级多步上下文串联），Roadmap 项，**不入门禁**（[12](12-zlbench-verification.md) §3） | |
| 3.9 | **HTTP/3 在压测侧不纳入硬门禁** | zlbench wiki [12 §1](../../zlbench/docs/wiki/12-known-limitations.md) 标 H3 为实验性；`/api/v1/benchmark` 的 SLA 门禁面向 HTTP/1.1 目标 | H3 数据只能作为观测，不能作为回归依据 |
| 3.10 | ~~**DoS 防护只覆盖 SYN；UDP/ICMP 限流零调用，两个字段无人读**~~ **已修复（2026-12-21）** | `allowUdp`/`allowIcmp` 接入 `engine.zig` 的 UDP 与 ICMPv4/v6 入口（超限计数并丢弃）；`max_connections_per_ip` 在 SYN Cookie 建连路径按源 IP 计数并在 `releaseSessionTcpBuffers` 精确释放；`enable_syn_cookie` 在监听器 SYN/cookie 分支真实门控（`false` 拒绝新 SYN 并计数） | 四维 DoS 防护（SYN/UDP/ICMP/每 IP）均可在热路径生效（`last_now_ns > 1e9` 前提与既有 SYN 一致）；`allowConnection` 仍为导出 API 未接线（[17](17-security-boundaries.md) §6.2） |
| 3.11 | ~~**DoS 阈值运维不可调**~~ **已修复（2026-12-21）** | `zlink.Config` 新增 `dos: DosProtectionConfig`（`engine_init` 用 `cfg.dos`）；zlstack `Config`/TOML `[zlink]` 新增 `dos_max_syn_per_sec`/`dos_max_udp_per_sec`/`dos_max_icmp_per_sec`/`dos_max_half_open_connections`/`dos_max_connections_per_ip`/`dos_enable_syn_cookie`/`dos_enable_udp_limit`/`dos_enable_icmp_limit`，由 `runtime/core/dos_mapping.zig` 映射并重新生成 `CONFIG_REFERENCE.md` | 阈值可随 `zlstack.toml` 配置；变更仍需重启（未纳入 mgmt sysctl 运行时热改） |
| 3.12 | **`authenticatePeer` 注释与实现不一致**（P0 误导，安全面） | `zlstack/src/ipc/uds/server.zig` L119–150：文档注释写「仅允许同 UID 进程连接（**root 可连任意**）」，但函数体只比 `cred.uid != my_uid`，**无 `uid == 0` 例外分支** | 实现是**更严**的（root 连不上非 root daemon），不构成漏洞，但会误导接入方与排障者——“我是 root 为什么被拒”。同时该方法**只有数据面 accept 一个调用点**（L237），管理面未复用（[17](17-security-boundaries.md) §3–4） |
| 3.13 | ~~zlstack `Config` 里有 7 个字段只写不读~~ **已清理并更正（2026-12-20）** | 删除 6 个确认无读取点的字段：`af_xdp_mode`/`af_xdp_bind_try`/`af_xdp_try_xsk`/`af_xdp_poll_fd`/`af_xdp_port`/`explicit_iface_ipv6`（`Config`/`TomlConfig`/`WorkerConfig` 与映射、env 覆盖一并移除；`docs/CONFIG_REFERENCE.md` 重新生成）；旧配置写这些键时非严格模式按未知键告警、`ZLSTACK_CONFIG_STRICT=true` 拒绝启动。两处原记录有误已更正：① `rt_tcp_msl_ms` 有真实读取点（`mgmt_sysctl.zig` 的 `zlink.tcp_msl_ms` 读写路径），保留（运行期热路径是否消费见 §2.7）；② `flow_ctrl_enabled`/`flow_ctrl_sample_interval_ms` 是 `[zlink]` 段已接线字段（`config.zig` 映射、`backend/af_xdp/flow_ctrl.zig` 消费），此前只是 `zlstack.toml` 注释放错区块，已移入 `[zlink]` 段 | 死字段不再出现在配置手册与参数指南中；所有 6 项在 `Config` 文档口径里消失 |
| 3.14 | ~~`worker_mode = "adaptive"` 当前等价于 `many_to_many`，三个自适应阈值无人消费~~ **阈值已移除（2026-12-20）** | `adaptive_low_load_qps`/`adaptive_high_load_qps`/`adaptive_sample_interval_ms` 已从 `Config`/`TomlConfig`/`WorkerConfig` 全部移除（原四跳零消费）；`worker_mode` 的消费点未变：`.adaptive` 与 `.many_to_many` 仍走同一分支（`runtime/core/runtime.zig` 两条 arm 同调 `driveQueueLocal`，`runtime/core/bootstrap.zig` 为 `== .many_to_many or == .adaptive` 合并判断） | 阈值不再出现在 `CONFIG_REFERENCE.md`/参数指南中，消除"改了有反应"的误导；`worker_mode = "adaptive"` 仍为 `many_to_many` 别名，若未来实现分档调度需重新引入阈值字段 |
| 3.15 | **错误码解码未做范围校验**（原 P1，**已于 2026-10-31 修复**，保留作回归基线） | 修前：ABI 规则允许新增错误码且值不复用（`zlstack-abi/src/error.zig` L7–8），而消费方用 `@enumFromInt(status)` 直接解码——`zlcore/src/backends/zlstack/ipc_client_conn.zig` L91、`direct_socket.zig` L115/L146；`Error` 是穷尽枚举（无 `_` 兜底）。修后：`std.enums.fromInt` + `orelse`（`ipc_client_conn.zig` L110、`direct_socket.zig` L122/L156） | 原后果：daemon/SDK 新增 `-13` 时，旧 zlcore 在 Debug/ReleaseSafe 下 **trap**、ReleaseFast 下是未定义值——这不是"优雅地报 UNKNOWN"。现统一降级为 `error.IpcUnknownStatus`（原值经 `lastUnknownIpcStatus()` 留存 + warn）或 `SendFailed`/`RecvFailed`；回归用例 `ipc_client_conn.zig` L138/L157、`direct_socket.zig` L284/L293（`cd zlcore && zig build test` → 161/161）。全链与三套词表见 [21](21-error-semantics.md) §4.2 |
| 3.16 | ~~错误码头文件与枚举之间无值一致性门禁~~ **已修复（2026-12-06）** | 清单生成 `zstack_abi_contract.h`；`contract_test.zig` 断言枚举/能力位/尺寸与生成常量一致；`ci_gate.sh` Stage 0 运行 `generate.py --check`，Stage 7 阻止契约字面量回潮 | 手改生成物或改一边漏另一边会被 CI 拒绝；`zig-out/` 仍是构建产物，但安装步骤会同时更新 `zstack_abi_contract.h` |
| 3.17 | ~~zlbench 控制面对外绑定在无令牌时只告警、不拒绝~~ **已修复（2026-12-20）** | 2026-12-11 曾放宽（`82c6ce1`）为只告警；现 `webui.zig`/`agent.zig` 恢复 fail-closed：非回环 + 无 `ZLBENCH_API_TOKEN` 拒绝启动（退出码 2），显式旁路仅 `ZLBENCH_INSECURE_UNAUTH_BIND=1`；`test_controlplane_security.sh` 第 1 节断言已同步 | 无令牌非回环绑定不再可启动；systemd 部署叙事（对外监听必须配令牌）与实现一致 |
| 3.18 | **zlwebserver HTTP/1.1 pipelining 只覆盖简单请求** | `appendPipelinedResponses` 仅在明文 H1、非 HTTP/2、非 TLS、无代理/Upgrade/body 且响应完整到达时合批；其余情况逐响应发送 | 该优化不代表通用 pipelining 支持；复杂请求仍需逐条处理 |

## 4. P2 缺口：工具链与验证覆盖

| # | 项 | 证据 | 影响面 |
|---|----|------|--------|
| 4.1 | **CI workflow 覆盖 9/10 代码仓，跨语言门禁仍依赖本机工具链** | 2026-12-31 复查：zlink/zlcore/zlquic/zlwebserver/zlstack-abi/zlstack-sdk/zlstack-cli/zlbench/zldns 有 `.github/workflows/`（zlstack-abi 为 `abi-ci.yml`）；**`zlstack` 无 `.github/` workflow**，其门禁由 `zlstack/scripts/gate/ci_gate.sh` 与手工执行承载。zlwebserver 另有 `scripts/ci_matrix.sh` 与 `scripts/http_interop_matrix.sh`；zlstack-sdk 跨语言门禁依赖 cargo/go/node/cmake 等外部工具 | workflow 存在不等于所有绑定都在 CI 默认路径执行；`zlstack` 仓的改动需要显式跑 `scripts/gate/ci_gate.sh`；跨语言回归仍需看矩阵配置 |
| 4.2 | ~~**`zlbench/plugins/` 只有文档没有代码**~~ **已澄清（2026-12-21）** | 已澄清为文档 Profile | `find zlbench/plugins -type f` → 仅 `envoy/ generic_http/ nginx/ zlstack/` 四个 `README.md`（无运行时插件）；`zlbench/docs/wiki` 索引已更名为「被测服务接入 Profile（文档）」，`plugins/README.md` 明确非运行时代码插件。对 zlstack 的四项观测仍由 `zlstack-cli` 视图读取，zlbench 不解析（[12](12-zlbench-verification.md) §8） |
| 4.3 | **H3 两端共用同一份 zlquic 代码 → 协议缺陷可能自我掩盖** | zlbench 的 H3 客户端**直接依赖** zlquic；zlwebserver 的 H3 服务端经 zlcore **间接使用**同一份 zlquic 实现（[12](12-zlbench-verification.md) §1、[10](10-applications.md) §6） | 补偿手段是第三方对照 `scripts/h3_interop_smoke.sh` + `h3_aioquic_server.py`（Python aioquic），但该脚本**需 Python 依赖、不入门禁** |
| 4.4 | **`USE_ZLBENCH=0` 时降级到 wrk，口径不可比** | `zlstack/scripts/run_6ip_*.sh` 模式：默认 `USE_ZLBENCH=1`，`sync_zlbench_to` 失败则 `USE_ZLBENCH=0` 回落 wrk | 同一脚本可能产出 zlbench 口径或 wrk 口径的数据，报告里若不记录实际引擎就无法横向比较 |
| 4.5 | ~~Python / Node 绑定是手工镜像的常量表~~ **已修复（2026-12-06）** | 四种绑定改为消费清单生成的 `*contract*` 常量文件；`generate.py --check` 防漂移 | 新增错误码/事件码自动同步 |
| 4.6 | **Go 绑定的库路径硬编码，无 env 旁路** | `zlstack-sdk/bindings/go` 内固定链接路径 | 与 §6.4 的"根目录脚本硬编码"同属一类：**受限/异构环境部署时最先出问题** |
| 4.7 | **SDK 未给 `-Dzlstack-lib-dir` 时 C 测试与示例直接 `addFail`** | `zlstack-sdk/build.zig` L113–120：`test-c`、`test-c-daemon`、`example-c` 变为失败步骤 | fail-closed 是正确取态，但意味着**默认 `zig build` 不覆盖 C 侧编译**，需显式传参 |
| 4.8 | **fuzz + ASAN 仅 zlink / zlquic 两仓具备** | `zlink/build.zig` 与 `zlquic/build.zig` 提供 `test-fuzz-smoke`、`test-fuzz-corpus`、`fuzz-asan`（zlquic 为 native 引擎、`tests/fuzz.zig` 覆盖 packet/frame/transport_params/QPACK/Huffman 解析边界，CI 门禁 2b 运行 smoke/corpus）；其余 8 仓无 fuzz 入口 | 其余仓的解析/状态机仍无模糊测试覆盖（[13](13-build-test-gates.md) §8） |
| 4.9 | **`zig fmt --check` 覆盖不完整** | 实测 `grep -rn "zig fmt"`：zlcore、zlquic 在 `ci_gate.sh` 内；zlink、zlbench、zlstack-cli、zldns 在 workflow 内；zlwebserver 仅在 `scripts/check_all.sh` 中；**zlstack / zlstack-abi / zlstack-sdk 三仓零命中** | 三仓的格式一致性靠人工；注意 `build.zig` 里的 `std.fmt.*`/`b.fmt()` 是格式化库函数，不属此类——`grep fmt` 不排除它们会得到假阳性 |

## 5. P3 口径：性能与基准数据的易误读点

| # | 项 | 证据 |
|---|----|------|
| 5.1 | **§24 多语言矩阵没有 `native` 对照组** | 违背 `dual-host-benchmark.md` §5 原则 2「所有 AF_XDP 性能数据应与 native 结果横向对比」；其中「Python 相比内核栈获得 **3~5 倍**性能跃升」属未实测推断（复现命令只有 `wrk → SUT`） |
| 5.2 | **权威文档章节编号有重复** | `grep -oE '^## [0-9]+' docs/dual-host-benchmark.md \| sort \| uniq -d` → `## 10`（L241 与 L272 两个 §10）。全文 25 个 H2、最大编号 24；只有 §21 标 `CURRENT` |
| 5.3 | **`test_rate_1000.sh` 头部阈值与代码不一致** | 注释声明 QPS ≥850 / Timeouts ≤15，代码是 `MIN_QPS=500` / `MAX_TIMEOUTS=35`（L151/L157），并在 L150 补了归因；注释未同步 |
| 5.4 | **同一脚本的 P99 断言是 fail-open** | `bc -l 2>/dev/null \|\| echo 0`——wrk 输出缺 P99 时表达式退化为 0，断言不触发即通过。共享库 `verify_qps_sample` 有硬校验，但该脚本未改用 gate_lib（[14](14-performance-baseline.md) §6） |
| 5.5 | **`baseline.json` 的档位序列是混合口径** | `levels` 中 5k/10k 的 `note` 写「1-App baseline」，20k/30k/50k 写「4-App」；而 `app_count` 顶层字段只有 `4`。「QPS 下降 >5% 判回归」是在跨 App 数序列上做的比较 |
| 5.6 | **RSS 漂移阈值两套数；SOAK 计划文档当前工作树缺失** | `zlstack/scripts/baseline.json` `resource_drift_limits.rss_max_growth_pct = 40`；历史 `docs/48H_STABILITY_SOAK_PLAN.md` §五红线为 `< 10%`（2026-12-31 核查该文档在当前工作树缺失，仅 git 历史可查）。引用必须注明口径来源 |
| 5.7 | **SOAK 的 `TARGET` 项不能被读成已完成** | 文档头即声明「不代表已完成 48 小时实测」；第八节 TARGET 列表明确：不是持续满负载、drop/ring/metrics 尚未实现硬件差值与 TX/CQ/SHM 守恒裁决、`kill -9` 测试未证明持有过真实连接与 SHM 借出、只用单 `LOADGEN_IP`、TLS 协商版本与 `XDP_TOTAL` 仍缺原始证据、Prometheus 是每轮快照非连续时序 |
| 5.8 | **静态 test 声明数 ≠ 运行用例数** | 全生态 `^test "` 静态 **3,179** 条（10 仓 `src/` + 有 `tests/` 的仓，2026-12-31 复查；另 29 个匿名块），而各仓 `zig build test` 的实际执行数受条件编译与 skip 影响。任何“测试数量”引用需说明口径（[13](13-build-test-gates.md) §4、[19](19-glossary.md) §3） |
| 5.9 | **发压端饱和时"上限未测到"** | §19 单 App 20k 档 `App CPU 100%（单核饱和）`→ 42,301 QPS 是单核算力天花板；判定能力在 `zlbench/src/stats/saturation.zig`（[12](12-zlbench-verification.md) §4） |
| 5.10 | **`cross-project-alignment.md` 曾双份存在（已清理）** | `zldoc/cross-project-alignment.md` 早期版本（三层架构边界）已被 [02-分层架构与依赖方向](02-architecture-and-dependencies.md) 替代，现**已删除**；`docs/cross-project-alignment.md` 为唯一权威。`zldoc/` 下的 `pressure_testing_methodology.md`、`regression-test-guide.md` 同样已删除（[18](18-doc-navigation.md) §5.4） |

## 6. P0/P1：运维与部署面的真实断链

| # | 项 | 级别 | 证据 | 后果 |
|---|----|------|------|------|
| 6.1 | **systemd 部署下 `zlstack-cli` 找不到管理 socket** | **P0** | daemon 默认 `DEFAULT_MGMT_PATH = "/var/run/zlstack-mgmt.sock"`（`zlstack/src/config.zig` L12，`zlstack.toml` L40 同值），而 unit 覆盖为 `ZLSTACK_MGMT_PATH=/run/zlstack/zlstack-mgmt.sock`；CLI 只自动连接 `/var/run/zlstack-mgmt.sock`（`contract.paths.mgmt`），**不含 unit 路径** | 值班照抄 `zlstack-cli top` 会报 daemon 不可达，误判为协议栈故障。必须 `-s /run/zlstack/zlstack-mgmt.sock`（[15](15-operations-runbook.md) §3.3、§5） |
| 6.2 | **unit 的驱动档位与基准口径不一致** | **P0** | `zlwebserver.service` 设 `ZLWEBSERVER_DRIVER=user`（`DecoupledSocketAdapter`），而源码默认是 `user-direct`（`zlwebserver/src/main.zig` L546–556），基准记录 §20 也按「4 App × user-direct 零锁直连」描述 | 用 unit 部署去复现 §19/§21 的数字必然对不上；两条路径的数据不可互相验证 |
| 6.3 | **`failover.sh --to-posix` 在 systemd 路径上失效** | **P1** | L106 `export ZLWEBSERVER_DRIVER=kernel` 后 L109 `systemctl restart zlwebserver`；systemd 用 unit 的 `Environment=ZLWEBSERVER_DRIVER=user`，**不继承 shell export**。只有走 `else` 分支（unit 未 enable 时 `nohup env ZLWEBSERVER_DRIVER=kernel`）才真正切换 | 不是静默失败：daemon 已停、App 仍以 user 档启动 → `check_port_ready` 30s 超时 → `exit 1`。但**"一键容灾"的宣称在启用 systemd 的机器上不成立**（[15](15-operations-runbook.md) §6） |
| 6.4 | **仓根脚本不受索引与门禁覆盖** | P1 | `zlstack.sh list --check` 只比对 `scripts/` 与 `tools/bench/`。仓根的 `zlstack/restart.sh`（`pkill -9` + 绝对路径 + 强制 `ZLSTACK_BACKEND=dpdk`）、`zlstack/kill_high_mem.sh`（**默认 20 GB 阈值、`kill -9`、无任何进程排除名单**）、`zlwebserver/{bench_af_xdp,bench_tap_vs_xdp,run_bench,start_webserver}.sh` 全在覆盖面外 | `kill_high_mem.sh` 与容量测试直接冲突：场景 A 门禁允许每连接 RSS ≤512 KB，131,072 连接的理论量级远超 20 GB → 会把 `zlstackd` 打死，且 `kill -9` 跳过 `TimeoutStopSec=30` 的优雅退出窗口 |
| 6.5 | ~~**`zlwebserver/bench_af_xdp.sh` 依赖已删除的路径与错误的网卡角色**~~ **已修复（2026-12-21）** | 已修复 | 脚本重写为参数化安全版：必须显式 `--interface`/`--target-ip`；`IFACE` 必须承载 `SUT_IP`；**默认路由（管理）网卡默认拒绝且 `--force` 不绕过**，仅显式 `--allow-management-nic`；XDP 对象只自动发现构建产物（`zlstack/bpf/af_xdp/xdp.o` 等）或 `--xdp-obj`；pin 目录隔离为 `/sys/fs/bpf/zlstack-bench-<pid>`，不再触碰生产 `/sys/fs/bpf/zlstack`；已有 XDP 程序时拒绝抢占；退出仅 detach 自己挂的 XDP 并清理自己的 pin 目录。CI 与 `scripts/check_all.sh` 经 `scripts/check_bench_scripts.sh` 做 `bash -n` 与错误网卡拒绝负路径测试 | **回归提示：禁止对管理网卡挂 XDP**（原缺陷为硬编码 `IFACE="ens18"` 与管理口 192.168.2.149、指向已删除的 `zlstack/test/xdp/`）；仍须显式指定数据面网卡与目标 IP |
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
| 7.6 | **早期"10 并发 timeout"分析已归档（已移出工作区）** | 原 `docs/af-xdp-concurrency-timeout-analysis.md` 状态 **HISTORICAL (2026-05)**，头部声明「涉及的 completion 闭包问题已在后续架构中彻底解决」；该历史件已按 `docs/open-source-cleanup-inventory-20261115.md` 移出工作区 | 该历史件不能作为当前并发缺陷的证据 |
| 7.7 | **`code-issues-report.md` 同样是历史件（已移出工作区）** | `docs/INDEX.md` §二标 **HISTORICAL**，并逐条指路：TIME_WAIT/MSL/OOO 问题「已在后续版本中全部修复」；该历史件已按 `docs/open-source-cleanup-inventory-20261115.md` 移出工作区 | 其中记录的失败现象（如空指针、整数溢出类）已无对应现网证据，不可作为现状引用 |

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
| HTTP/3 + QPACK | — | UDP 通道已通 | ✅ | ✅ `protocol/http3`（`-Dhttp3`，默认 `true`） | ✅ **默认 native（纯 Zig）**；hybrid（ngtcp2）可选；仅 QUIC v1，无 DATAGRAM；0-RTT 已实现（§3.6） | ✅ 自研 QPACK | **实验性，不入门禁**（§3.9）；两端共用 zlquic 有自我掩盖风险（§4.3） |
| WebSocket / gRPC | — | — | — | ✅ | — | ✅ `websocket.zig` + `protobuf.zig`（5 字节 Envelope） | 覆盖非 HTTP SUT 类型 |
| Checksum 卸载 | `OL_RX_CSUM_OK/OL_TX_CSUM/OL_TX_TCP_CSUM` 标志 | ✅ `offload_rx_checksum=true`（必须与 `disable_checksum` 配套，TOML L211–212 说明"为 false 时正常包被误判 checksum_fail 丢弃"）；TX 侧三项默认 `false` | — | — | — | — | 真实硬件卸载 |
| TSO / GRO | `OL_TX_TSO`；**软件 GSO 分段**（`session/types.zig` `tcp_tso_sends/segments` 统计） | TSO 无硬件通道（§3.4）；GRO 两阶段（A 硬件 `rx-gro-hw` / B 栈内软聚合），`offload_rx_gro` 默认 `false`（§3.2） | — | — | — | — | ⚠️ "硬件卸载"表述需精确到具体项 |
| IPv6 / 双栈 | ✅ | ✅ `verify_ipv6_dualstack.sh` | ✅ | ✅ | ✅ | ✅ `proto/address.zig` 支持 `[::1]` | [08](08-zlink-engine-integration.md) §7 |
| XDP 零拷贝 / UMEM 借出 | — | ✅ AF_XDP；DPDK 无借出通道（§2.6） | ✅ 零拷贝视图 | ✅ `user-direct` | — | — | [05](05-shared-memory-dataplane.md) |
| 运行时调参（`zstack_set_max_connections` / `set_close_timeout`） | 参数只在建引擎时一次性映射 | ❗ 写入原子但 **getter 零调用** | — | 另有 66 个 `ZLWEBSERVER_*` env 名（**启动期生效**，非运行时） | 无 env 入口 | 用 `--set` 热改自身参数 | ❗ **两端各断一次**且返回旧值看似成功（[20](20-configuration-wiring.md) §4） |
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
  `docs/INDEX.md` §三、`zlwebserver/bench_af_xdp.sh`（原 L12–20，2026-12-21 已重写修复，见 §6.5）、`zlstack/kill_high_mem.sh` L1–40、`zlstack/test/`（无 `xdp/`）。
- 安全侧新增条目：`zlcore/src/backends/zlstack/socket.zig` `peerAddr()`（2026-12-21 已接 daemon peer passthrough v2，IPv4+IPv6）、
  `zlcore/src/impl/posix/socket.zig` L463–471、`zlwebserver/src/filter/firewall.zig` L84–97、
  `zlwebserver/src/core/config.zig` L89–110（guard/firewall 默认 `enabled=false`）、`zlwebserver/src/filter/guard.zig` L1–26、
  `zlink/src/core/dos_protection.zig` L14–55/L122–159 与 `engine_tcp.zig` L1835–1841/L2257/L2383（消费点）、
  全仓 `grep allowUdp|allowIcmp|max_connections_per_ip|enable_syn_cookie`（仅定义行），
  `zlstack/src/ipc/uds/server.zig` L119–150/L237，`git -C zlwebserver ls-files -s certs/` + `check-ignore`（无输出）+ `openssl x509`。
- 平台边界：`zlstack/src/backend/af_xdp/{umem.zig L6–8,ring_init.zig,main.zig L520,L1434}`、
  `docs/{af-xdp-concurrency-timeout-analysis.md,code-issues-report.md}` 历史件已移出工作区（见 `docs/open-source-cleanup-inventory-20261115.md`）。
