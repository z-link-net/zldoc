# 08 zlink 协议引擎集成

> **文档状态：CURRENT（2026-12-31 源码核查；含延时 ACK 上限定时器 / defer_pure_ack / 会话诊断 / 哈希优化）**
> zlink 是生态里唯一的**协议引擎**：被 zlstack 嵌入，自身不持有任何 I/O 资源。
> 本页写「zlstack 如何把 zlink 接进运行时」，引擎内部算法以
> [zlink Wiki](../../zlink/docs/wiki/Home.md)（22 页）为准。

## 1. 引擎的四条设计原则（决定所有集成形态）

[lib.zig](../../zlink/src/lib.zig) L1–22 的项目定位原文：

```text
后端无关：不依赖 AF_XDP/TUN/TAP/DPDK 等具体 I/O 后端
外部驱动：无内置事件循环，由调用方控制时间推进
零拷贝  ：引用计数缓冲区，避免数据包拷贝
O(1) 查找：三层哈希索引的会话表
```

同一文件对边界做了**分档声明**，这是跨仓契约的根据：

| 档 | 含义 | 覆盖 |
|----|------|------|
| **FROZEN（稳定主边界）** | 「已冻结，禁止重命名或修改基本借用生命周期契约」 | `engine` / `handles` / `event` / `deadline` / `traits` |
| **STABLE** | 配置与协议模块，字段语义可能微调 | `config`、`types`、`l2`/`l3`/`l4`、`cc`、`buffer`、`timer`、`session_types` |
| **Internal-only（`@internal`）** | 接口可能随时变更，不应被下游按模块名引用 | `batch`、`mem_pool`、`tcp_rtx`、`session_table`、`tcp_table`、`udp_table`、`engine_tcp`、`engine_session_api` |

> 收口入口的教训（lib.zig L123–124 原文）：
> 「顶层收口入口：下游（zlstack 等）需要排队待发 TX 帧时使用本符号。
> **不要**按 core 模块名 `engine_session_api` 引用，否则内部文件重命名会破坏跨仓契约。」
> 因此 `pub const setPendingTx = engine_session_api.setPendingTx;` 是唯一合法入口。

## 2. 引擎 API 的四个面

[core/engine.zig](../../zlink/src/core/engine.zig)（`pub fn` 摘要，按调用方向分类）：

| 面 | 符号 | 说明 |
|----|------|------|
| 构造 | `init` / `initWithCc` / `initWithFull` / `initInto` / `initWithFullInto` / `initWithFullIntoFromShared` / `deinit` | `...Into` 变体支持调用方提供存储（per-core 静态布置）；`FromShared` 变体服务跨 shard 共享 |
| 入站 | `ingestBatch(frames, now_ns)` / `processFrame(l2_buf)` / `cleanupUnprocessedBatch(frames, processed_count)` / `handleUdpRx` / `handleIcmpv4Rx` / `handleIcmpv6Rx` / `validate*Checksum` | 批量入口是唯一的组批路径；`cleanupUnprocessedBatch` 保证部分消费时的缓冲释放 |
| 时间推进 | `advance(now_ns)` / `advanceBounded(now_ns, timer_budget)` / `advanceWithTimeBudget(now_ns, timer_budget, time_budget_ns)` / `nextDeadline()` / `scheduleCustomDeadline(ns, value)` | **引擎不自己取时间**：`now_ns` 全部由调用方注入（「外部驱动」原则的直接体现） |
| 会话/收发 | `listen(6)` / `accept` / `connect(6)` / `openUdp(6)` / `createAcceptedTcp` / `send` / `sendBuf` / `sendExternal` / `sendTo(6)` / `peekTx` / `flushTx(out_array)` / `writeNextTx(out)` / `txRingDepth` / `countActiveNonListenerSessions` / `hasPendingAccept` / `findSessionByTuple` / `getTcpRxQueueId` / `setFlowCtrl` | TX 出口是 ring 语义 |

TX 出口的三档（引擎侧）：

```zig
peekTx() -> ?TxFrameMeta          // 只读窥视元数据
flushTx(out_array) -> usize       // tx_ring.popBatch，真实驱动路径应使用它（引擎侧 L653）
writeNextTx(out) -> !usize        // 兼容性序列化接口，适合测试/简单集成
```

zlink Wiki [12 §1 第 2 条](../../zlink/docs/wiki/12-limitations-roadmap.md)明确：
「`writeNextTx()` 是兼容性序列化接口……真实驱动路径应直接消费 `tx_ring`（`flushTx`）」。

## 3. 两个注入点：`CongestionControl` 与 `Platform`

[core/traits.zig](../../zlink/src/core/traits.zig) 头部自述「采用鸭子类型风格……通过函数指针表注入协议引擎」：

```zig
pub const Platform = struct {          // L160–170
    ctx: *anyopaque,
    random:      *const fn (ctx, buf: []u8) void,          // 哈希种子 / 序列号
    get_time_ns: *const fn (ctx) u64,                      // RTT / 超时
    log:         *const fn (ctx, level, msg) void,
};

pub const CongestionControl = struct { // L57 起，同为 vtable
    ctx, algorithm: AlgorithmId, ...
};
pub const AlgorithmId = enum(u8) { noop, newreno, bbr, bbr2, custom };
```

内置实现：[l4/tcp/cc_newreno.zig](../../zlink/src/l4/tcp/cc_newreno.zig)、
[cc/bbr.zig](../../zlink/src/cc/bbr.zig)、[cc/bbr2.zig](../../zlink/src/cc/bbr2.zig)（叠加丢包率/ECN/RTT 三类信号）、
[cc/estimator.zig](../../zlink/src/cc/estimator.zig)、[cc/pacer.zig](../../zlink/src/cc/pacer.zig)。
`AckInfo`（L31–50）为高级 CC 提供 `bytes_in_flight / lost_pkts / sacked_pkts / is_rtx / at_rto`
（PRR / TLP / BBRv2 所需），并注明 Karn 算法下重传 ACK 的 RTT 采样应为 0。

> ⚠️ **必须如实登记的现状**：zlstack 工厂实际传入的是 `zlink.traits.defaultPlatform()`
> （[protocol_engine_factory.zig](../../zlstack/src/runtime/core/protocol_engine_factory.zig) L91）。
> 默认实现为：`random` → `getrandom(2)`；`get_time_ns` → `std.c.clock_gettime(MONOTONIC)`（vDSO）；
> `log` → `std.debug.print("[zlink:<level>] <msg>")`（注释说明选 stderr 以免被 Zig 测试器判为错误）。
> zlink 自身的注释写着「生产环境应通过 Platform 接口注入自定义实现（如对接现有日志系统、使用特定时间源）」——
> **zlstack 未注入定制 Platform**。登记于 [16](16-known-limitations.md) §3。
> 拥塞控制则是真注入的：`context.setCongestionControl(cfg.tcp_congestion_control)` + `context.cc.interface()`。

## 4. zlstack 侧的映射工厂

`protocol_engine_factory.create(allocator, cfg, context)` 是**唯一**的引擎构造点（文件自述
「Protocol Engine construction independent of AppRuntimeWorker」）。它做三件事：

### 4.1 配置直传（约 50 个字段）

`iface.{ip,netmask,mtu,mac,gw}` / `iface_ipv6` / `tcp.*` / `tables.*` / `memory.pool_size_{2048,512,256}` /
`packet_headroom` / `reassembly.ipv{4,6}_*` / `offload.{rx_checksum,tx_ip_checksum,tx_tcp_checksum,tx_udp_checksum,tx_tso,rx_gro}` /
`timers.*` / `tcp.syn_cookie_*` / `tcp.icmp_rate_*`。

### 4.2 钳制与告警（把失败拉近配置源头）

```zig
// zlink 的 validate() 拒绝 > 32768（ConnRxQueue 的容量形参是 u16）；
// 在映射层就钳制并告警，避免错误发生在远离配置来源的引擎初始化处（fix-plan ZL-14）
if (cfg.max_rx_frames_per_conn > 32768) warn(...clamping);
zcfg.tables.max_rx_frames_per_conn = @min(cfg.max_rx_frames_per_conn, 32768);
zcfg.tables.timer_capacity = @min(cfg.timer_capacity, 65536);   // MAX_TIMERS
```

Nagle 的处理方式值得单独记（L68–72 原文注释）：

```zig
// zlink 未实现 Nagle：发送路径总是立即发送（等价 TCP_NODELAY）。
// 保留直传，让 zlink validate() 以 NotSupported 硬失败，而不是静默无效
if (cfg.tcp_enable_nagle) warn("tcp_enable_nagle=true is not supported by zlink (no Nagle implementation)");
zcfg.tcp.enable_nagle = cfg.tcp_enable_nagle;
```

引擎侧对应 [core/config.zig](../../zlink/src/core/config.zig) L283–285 `if (cfg.tcp.enable_nagle) return types.Error.NotSupported;`，
并有单测断言该拒绝（L448–450「静默无效改为显式失败」）。

### 4.3 运行期接线

```zig
zcfg.single_threaded = true;                 // ← 硬编码，非配置项：每核一引擎
engine.* = try zlink.Engine.initWithFull(allocator, zcfg, context.cc.interface(), zlink.traits.defaultPlatform());
context.setEngine(engine);
engine.setFlowCtrl(&context.flow_ctrl.inner);   // 流控状态注入（dos_protection / resource）
arp_preload.preloadFromKernel(engine);          // 冷启动从内核 ARP 表预热，避免首包等 ARP 解析
```

`preloadFromKernel` 是 AF_XDP 旁路路径的关键补偿：内核邻居表里已有的 MAC 直接搬进引擎 ARP cache，
首个业务包不必等待 ARP 往返。

## 5. 每核一引擎与跨 shard 查找

引擎「无内部锁；跨线程仅 SPSC 环一种原语；多核靠每核一个 Engine（session/pool/ring 均 per-core 设计）」
（[zlink Wiki 12 §1 第 6 条](../../zlink/docs/wiki/12-limitations-roadmap.md)）。

为支持「流在别的 shard 上」，`lib.zig` L126–132 导出三个跨 shard 原语：

| 符号 | 用途 |
|------|------|
| `SharedFlowResult` | 共享流缓存查找结果，含连接句柄**及其所属 shard** |
| `SharedFlowLookupFn` | 跨 shard 流缓存查找回调 |
| `SharedSessionLookupFn` | 跨 shard 会话查找回调 |

引擎侧配合点：`findSessionByTuple(...)` 返回 `?SharedFlowResult`、`getTcpRxQueueId(conn)` 返回连接所属 RX 队列、
`initWithFullIntoFromShared` 允许新引擎接入既有共享结构。句柄本身也自带 shard 位段（[03](03-abi-contract.md) §4）。

## 6. 时间推进闭环（调用方职责）

因为引擎无事件循环，zlstack 必须在 processing worker 里把「时间」喂进去：

```text
[IO worker]  backend.recvBatchPkt → PacketDesc                （05/07）
      ↓
[processing worker]  stage = ingest   → engine.ingestBatch(clones, now_ns)
                     stage = advance  → context.advanceWithTimeBudget(now_ns,
                                              max(timer_budget,1), time_budget_ns)
                     stage = tx_agg   → shard.protocol.flushTx(packets[0..batch_limit])
                     stage = publish  → 投递 SHM RX 环
```

对应源码位置：
[app_protocol_runtime.zig](../../zlstack/src/runtime/app/app_protocol_runtime.zig) L478（`advanceWithTimeBudget`）、
L527–535（`flushTx` 薄委托 `engine.flushTx`）、
[app_runtime.zig](../../zlstack/src/runtime/app/app_runtime.zig) L799（批量 `flushTx`）、
L680（`engine.txRingDepth() != 0` 作为「仍有活干」判据之一）、
[zig_api.zig](../../zlstack/src/abi/zig_api.zig) L1347（调试 API 手工 `advance(monotonicNowNs())`）。
观测口径：`pipeline_counters.tx_enqueue` 定义为「`engine.flushTx()` 返回的包数（TCP output 进入 TX 管道）」
（[pipeline_counters.zig](../../zlstack/src/observability/pipeline_counters.zig) L67）。

`nextDeadline()` / `scheduleCustomDeadline()` 让调用方可以**睡到下一个定时器到期**而不是空转——
这与 [05](05-shared-memory-dataplane.md) §5 的 need_wakeup 睡眠协议是同一设计取向的两处落地。

## 7. 引擎内部关键结构（跨仓视角只需知道的几点）

| 子系统 | 落位 | 集成相关的事实 |
|--------|------|----------------|
| 会话表 | `session/{table,tcp_table,udp_table}.zig` | 三层哈希（主桶链 + 组相联 8 路），O(1) 查找；监听器**仍占 TCP 槽位**，可建连接 = `nextPow2(max_tcp_conn) − 监听器数`（设计而非缺陷） |
| 内存池 | `mem/{pool,buffer}.zig` | 三级 slab 固定 2048 / 512 / 256；`PacketBufHot` 严格 64 B 缓存行（`buf_addr 8 + ol_flags 8 + data_off/data_len/buf_len/refcnt/owner_core 各 2 + l2/l3/l4_len 各 1 + pad 3 + next 8 + seq 4`），`next`/`seq` 被特意移入 Hot 以避免链表与 TCP 排序跨缓存行 |
| 定时器 | `timer/{timer,wheel}.zig` | 分层时间轮；`DEFAULT_TIMER_CAPACITY = 4096`（注释：降到 4096 是为避免冷启动 65536×4 大数组的 page fault）、`MAX_TIMERS = 65536`；事件类型含 `tcp_retransmit / tcp_close_timeout / tcp_persist / tcp_keepalive / tcp_tlp(RFC 8375) / arp_timeout / custom` |
| TCP | `l4/tcp/*` | 状态机 `tcp_state.zig`、SACK 计分板 `tcp_scoreboard.zig`（丢失段检测 O(N)）、DSACK `tcp_dsack.zig`、重传 `tcp_rtx.zig`；无状态 SYN Cookie（32 位 SipHash）；延时 ACK 上限定时器（`delayed_ack_timeout_ms` 默认 40ms ≤500ms）与 `defer_pure_ack`；会话表哈希在 x86_64 SSE4.2 下走 CRC32C，PCB 索引 backward-shift 删除；`ZLSTACK_TCP_SESSION_TRACE`（非空且非 0）打开异常关闭轨迹 |
| L2/L3 | `l2/{ethernet,arp}.zig`、`l3/{ipv4,ipv6,icmpv6,ndp,iface,route,ipv{4,6}_reassembly}.zig` | **不处理 VLAN**（ethernet.zig 注释：仅 14 字节基础头）；IPv6 扩展头 {0,43,51,60} 已跳过、分片走重组 |
| 批量 | `core/batch.zig` | `BATCH_SEGMENT_LIMIT = 64` 为段宽（固定），`BATCH_SIZE` 为 `ingestBatch` 组批深度（可配置）——两者语义不同 |
| 防护 | `core/{flow_ctrl,dos_protection,resource}.zig` | 由 `engine.setFlowCtrl()` 注入；与 zlstack 的 `runtime_pressure.zig` 相连 |

## 8. 与 zlquic / zlcore 的关系

| 关系 | 事实 |
|------|------|
| zlink ↔ zlquic | **无依赖**：zlquic 默认纯 Zig native 引擎，hybrid 路径才用 ngtcp2；加密/传输均经 `provider` 抽象注入（[09](09-zlcore-dual-backend.md)） |
| zlink ↔ zlcore | **禁止依赖**：zlcore 侧有 CI 静态审计，`@import("zlink")` 出现即失败（[02](02-architecture-and-dependencies.md) §3.3） |
| zlink ↔ zlstack | 唯一消费者；`zlstack/build.zig.zon` 以 `.path = "../zlink"` 引入，且 `@import("zlink")` 范围受 `audit_app_ipc_deps.sh` 白名单约束（[02](02-architecture-and-dependencies.md) §3.2） |
| zlwebserver | 完全不 import zlink：应用只面向 zlcore 门面（[10](10-applications.md)） |

zlink 自身 `build.zig.zon` 无任何依赖（仅 `std`），`minimum_zig_version = "0.16.0"`、`version = "0.1.0"`，
因此可以独立构建与测试——这是「引擎必须可独立验证」原则的直接体现。

## 相关页面

- [02-分层架构与依赖方向](02-architecture-and-dependencies.md) §3.2（谁可以 import zlink）
- [06-端到端调用时序](06-end-to-end-flows.md) §5–6（引擎在链路中的位置）
- [07-驱动后端：AF_XDP / DPDK / TAP](07-backend-drivers.md)（引擎与驱动的分界）
- [16-生态级已知限制与负面清单](16-known-limitations.md)（TCP/IPv6/RFC 覆盖度）

## 编写依据

- 设计原则与分档：`zlink/src/lib.zig` L1–132。
- 引擎 API：`zlink/src/core/engine.zig` `pub fn` 清单（L205–683）。
- 注入点：`zlink/src/core/traits.zig` L1–170、L172–200（默认实现）。
- 工厂：`zlstack/src/runtime/core/protocol_engine_factory.zig` L9–92（含钳制、Nagle 注释、
  `single_threaded=true`、`defaultPlatform()`、`setFlowCtrl`、`preloadFromKernel`）。
- Nagle 拒绝：`zlink/src/core/config.zig` L174–175、L283–285、L448–450。
- 时间推进落点：`zlstack/src/runtime/app/app_protocol_runtime.zig` L478/L527–535、
  `app_runtime.zig` L680/L749–799、`abi/zig_api.zig` L1347、`observability/pipeline_counters.zig` L67。
- 内部结构：`zlink/src/{mem/buffer.zig,timer/timer.zig}` 头部与常量、
  `zlink/docs/wiki/12-limitations-roadmap.md` §1（VLAN/Nagle/监听器槽位/单线程等条目）。
