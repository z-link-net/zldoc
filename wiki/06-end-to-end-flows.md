# 06 端到端调用时序

> **文档状态：CURRENT（2026-12-31 源码核查；含 Shard-Direct 注册/TX 与 pull-only RX）**
> 本页把 [04](04-control-plane-ipc.md)（控制面）与 [05](05-shared-memory-dataplane.md)（数据面）串成可跟踪的调用链。
> 所有箭头都对应**真实函数与文件行号**，不是概念图。

## 1. daemon 启动：Idle Mode + 按需初始化

[zlstack/src/main.zig](../../zlstack/src/main.zig)（228 行，全为启动/关停逻辑）：

```text
1. 信号装配     SIGINT/SIGTERM → signalfd；SIGPIPE → SIG_IGN（L143–163）
                注释：写已关闭的 App UDS 必须 fail-closed，sendmsg 亦用 MSG_NOSIGNAL
2. 加载配置     config.load(allocator)                                          （L165）
   ⚠ 「运行时推迟到 App 首次注册端口时按需初始化」（L166 注释）
3. 观测系统     trace.initShm() + trace.start()（失败仅 warn，不阻断启动）      （L170–174）
4. App IPC 服务  uds_server.start(cfg.ipc_path)                                 （L180）
                + uds_state.initAdaptivePollWake()
5. 管理面服务    mgmt_api.start()（失败仅 warn）                                 （L184）
6. 主线程阻塞    signalfd 可用 → 即时唤醒；否则 100ms 轮询                        （L194–217）
   关停顺序     uds_server.stop() → runtime.shutdown() → mgmt_api.stop() → trace.stop()
```

**关键事实**：第 6 步显式注明「不在此处衍生 Shard 驱动工作线程」——
Worker 生命周期由 App 注册事件动态管理（L188–190）。
日志 `zlstackd is fully operational (Idle Mode)` 是**设计状态**，不是异常：
daemon 空转不建 backend，首个 App `bind_port` 才触发后端与 worker 建立。

推论：压测/排障时看到 daemon 常驻但无 XSK/无 worker，是尚未有 App 注册，不是启动失败。

## 2. App 启动：`initRuntime()` 的事务式初始化

[ipc_client.zig](../../zlcore/src/backends/zlstack/ipc_client.zig) L207–373（zlcore 侧，SDK 与 zlwebserver 共用）：

```text
状态机 CAS       uninit/failed → initing → ready           （失败 → failed + rollbackPreReadyInit）
                 并发调用者在 initing 上 Thread.yield() 自旋等待；session_lost 直接返回错误
1 loadRuntimeConfig                                            L231
2 预置 128 个 worker_epoll 状态 + 各 4096 容量事件队列          L236–246  ← 避免 accept 突发下 realloc
3 connectUnixSeqpacket(ipcSocketPath())  主 UDS               L248–252
4 createBackendPoller() + ensureWorkerEpolls()                L253–258
5 追加最多 3 条额外 UDS 连接（共 ≤4）                          L266–283
   ↳ 目的注释：daemon 按 fd 哈希把连接分到不同 UDS worker，实现跨 worker 并行 IPC
6 register_app（仅这一步持 control_mutex）                     L290–296
   ↳ requested_abi_version=5（Shard-Direct 必需）；响应能力位须含 NEG_CAP_SHARD_DIRECT
   ↳ 注释明确：SHM open/mmap 属进程本地工作，持锁会阻塞主线程的 listenOnAllShards
7 读 resp → mmap 整个池                                        L303–329
   ↳ open(resp.hugepage_path) → mmap(RDWR, SHARED, pool_size) → 立即 close(fd)
8 按 poolRegionOffsetsWithHeaderSize() 摆位各区域指针          L336–357  ← F3：不再手工复刻偏移走位
   ↳ zlcore 的 mapRegisteredPool 调用 ShmPool.validateMappedPool，校验 magic/version/layout_hash/size/ring/control
9 control_shm 指针取自 resp.control_shm_offset（>0 才映射）    L360–364
10 缺失 NEG_CAP_SHARD_DIRECT → 直接失败（旧数据面已移除）       L548–552
11 shard_direct_attach(18) → 收 1 个 memfd → mmap + validateHeader 并逐项比对响应几何/偏移/hash
   ↳ attachShardDirectIn；失败释放映射/fd 并导致 initRuntime 失败
12 init_state ← ready + 打印协商结果（abi 版本/容量/capabilities）
```

`register_app` 在协商 `NEG_CAP_WORKER_RX_EFD`（v4）时返回 **`2 + worker_count` 个 fd**
（`[rx_efd, tx_efd, worker0..N-1]`，上限 16 个 worker），否则 2 个（rx/tx eventfd）；
`shard_direct_attach` 成功时再返回 **1 个 region memfd**；
批量 accept 一次可返回 `2 × ACCEPT_BATCH_MAX` 个 eventfd。

## 3. 监听：`listen(port)` 与失败回滚

L821–863：

```text
initRuntime()                       ← 幂等，已 ready 直接返回
control_mutex.lock()
issueIpcCommand(.bind_port, {port}) → BindPortResp{status, listener_id}
status != 0 → mapIpcError(resp.status)
本地 create(Connection) + putConnCached(listener_id)
   ├─ 任一本地失败 → 发 .close_conn 回滚 daemon 侧 listener（避免孤儿监听占端口）
   └─ 回滚本身失败仅 swallowed.note(.ipc_best_effort)
返回 listener_id（句柄 bit47 = 1 标记 listener，见 03 §4）
```

`listenOnAllShards(port)`（L920）走 `.bind_port_all`（消息类型 8），把监听广播到所有 processing shards；
其本地收尾由 `cacheBoundListener()` 统一处理回滚（L868 起）。

## 4. Accept：**两层回退**

`acceptBatch(listener_id, max_count, out_conns)`（L1113–1180）按「最省系统调用优先」排列：

| 层 | 介质 | 条件 | 说明 |
|----|------|------|------|
| ① | `AppControlShm.popAcceptBatch(entries[0..want])` | 控制环已映射 | **完全绕开 UDS**；`want = min(max_count, ACCEPT_BATCH_MAX=64)` |
| ② | UDS `.accept_conn_batch` 命令 | 控制环取空 | 响应校验 `fd_count`：共享通道模式须为 0，否则必须 `2 × count` |

命中层可观测：`zlcore.impl.socket.getSocketStageSnapshot()` 暴露
`accept_from_control_ring` / `accept_from_uds` 两个有效累计计数（按成功安装的连接数计）；`accept_from_shm_ring` 仅为已发布 C ABI 结构保留，恒为 0。

两层共同的**守恒纪律**（代码注释原文）：

- 只有 `installShmAcceptedConn(conn_id, queue_id)` 成功才写入 `out_conns`；
  失败槽位已被补偿 close，**绝不进入返回值**——此前返回 `popped` 会把失败连接上报为成功；
- 全部安装失败时**继续下一层**取新连接，而不是返回 0 或幽灵计数；
- ② 层 `errdefer` 逐个回滚已建立但未返回的连接（含 `connEpollDelOwner`）。

`recordAcceptActivity()` 用于唤醒侧的活跃度记录。

## 5. RX 全链路（网卡 → App 用户缓冲区）

```text
NIC → XSK/UMEM（或 DPDK / TAP）
   │  IoPlane worker：recvBatch / recvBatchPkt → PacketDesc
   ▼
zlink 引擎：L2/L3/L4 解析 + SessionTable 查找 + TCP 状态机推进
   │  产出 payload 在引擎池的 PacketBuf
   ▼
投递裁决（两条并存路径）
   ├─ 直投  shm_forward.tryDirectDelivery() → rxPushShardDetailed(shard_idx, desc)   ← 绕过 MPSC/UDS worker
   │        appIsAwake()==true ⇒ 跳过 write(eventfd)
   └─ 冲刷  delivery_flush（worker 批量），同样按 appIsAwake 决定是否唤醒
   ▼  需要载荷入池时：completion_scan 的 allocBuffer + getBufferSlice + @memcpy
SHM RX 环（总环 SPMC / per-shard SPSC 子环 / UDP 子环）+ eventfd（按需，per-worker efd 协商后定向唤醒）
   ▼
App：worker_epoll 收到 rx_eventfd → drainRxRingForWorker → per-conn rx_descs 队列
   ▼
AppShard 内部 typed RX（pull-only SPSC）：worker 主动 shardDrainTypedRx → popRxSpscForShard
   → 按 rx_pull_short_idle_us / rx_pull_deep_idle_ms 退避；无推送/mailbox（旧 rx_handoff、
   runtime_rx_mailbox 已删除，rx_spsc 开关已移除）
   ▼
recv(conn_id, out)：partial_desc 续读 + rx_head 索引消费（避免 orderedRemove(0)）
```

引擎侧的零拷贝采纳（`typed_rx_zero_copy`）发生在**协议引擎内部**（`rxCargo()`，
[app_runtime.zig](../../zlstack/src/runtime/app/app_runtime.zig)），
决定「把物理缓冲区直接采纳」还是「克隆进引擎池」，见 [05](05-shared-memory-dataplane.md) §6.2。
RX 属主命令每轮受 `rx_owner_command_budget` 限制（默认 64），预算耗尽保留 pending 并轮转。

processing worker 的阶段划分（`PWorkerStage`，[worker_stage.zig](../../zlstack/src/runtime/worker/worker_stage.zig) L29–40）：

```text
dispatch_dequeue → ingest → advance → drain_signals → tx_agg → publish
                                                        （shm_fwd 独立计时）
```

即 §11 观测导出里 `stage` / `pipeline` 文件的行标签来源。

NAPI 式 Drain 状态机同样在此文件：`sleeping → active → busy/idle → sleeping`，
阈值 `BUSY_THRESHOLD=4`、`BUSY_DEGRADE_THRESHOLD=16`、`IDLE_THRESHOLD=4`、
`BUSY_POLL_US=30`、`BUSY_POLL_ITERATIONS=3`。

## 6. TX 全链路（App 用户缓冲区 → 网卡）

### 6.1 拷贝式 `send()`

[transfer.zig](../../zlcore/src/backends/zlstack/transfer.zig)：

```text
stats.ipc_send_calls += 1
getConnCached(conn_id) → error.BadFd
c.mutex.lock()；state == closed → ConnectionResetByPeer
buffer_size == 0 / buf.len == 0 → WouldBlock / 返回 0
shmAllocBufferWithWatermark(false) → null 即 WouldBlock      ← 水位背压
write_len = sendChunkLen(buf.len, buffer_size)                ← POSIX 部分写契约
@memcpy(slice[0..write_len], buf[0..write_len])
shard_direct_tx.routeFor(shm_ctx, c.shard_id) → null ⇒ 失败（不回退旧 ring）
shard_direct_tx.pushCopy(route, conn_id, buf_idx, 0, len, 0) 失败 → shmReleaseBuffer + WouldBlock
shard_direct_tx.wakeShardIfSleeping(shm_ctx, route.shard)     ← 目标 worker 睡眠时才 futex WAKE
```

旧 `txPushWithStatus` / 共享 `app_tx_eventfd` 唤醒链与 `tx_drain*.zig` 已移除；Shard-Direct
`app_tx_submit` lane 由 daemon AppShard 在
[shard_direct_consume.zig](../../zlstack/src/runtime/app/shard_direct_consume.zig) 直接消费，
partial/WouldBlock 保留 pending 重试，每轮受 `tx_submit_budget_bytes`（默认 256 KiB）与
`tx_submit_budget_time_us`（默认 200us）约束。

**部分写契约**（注释原文指向 `docs/03_api.md`）：`buf` 超过单个 SHM buffer（默认 2048B）时只写前缀并返回实际写入量，
调用方按 `sent += n` 续发；`pipeline` / `tls_engine` / `decouple_adapter` 都依赖此语义。
这里若 fail-closed，>2048B 的普通响应与 16KB TLS 握手会被直接中断。
观测面：`zlcore.impl.socket.getSocketStageSnapshot().tx_partial_writes` 累计部分写次数。
SDK 通过 `zstack_get_socket_stats()` 暴露同一组计数（含 accept 两层）；进程内 zlcore 调用方也可直接读快照。

TX 通知的活跃度保障：事件循环每回到 `waitOn` 边界**无条件** `flushPendingTxNotify()`
（[poll.zig](../../zlcore/src/backends/zlstack/poll.zig) L24），所以批处理不会让数据滞留；
`sendBatchMulti` 尾部同样兜底落盘。

### 6.2 借出式 `sendLent()`（UMEM 直写）

L147–176，逐级回退到 `send()`：

```text
!hasUmemMapped()        → enableZeroCopyTxThrottled() 失败 → send()   ← 失败后 100ms 冷却，不再反复 UDS 探测
g_pool_header == null   → send()                                       （未启用借出池）
lendAcquireChunkForQueue(queue_id) 空 → send()                          （池耗尽）
lendGetSlice(...) 空    → lendReturnChunkForQueue + send()
shard_direct_tx.pushLent(route, conn_id, chunk, 0, len, generation) 失败
    → 归还 chunk + WouldBlock
shard_direct_tx.wakeShardIfSleeping(shm_ctx, shard)                    ← FLAG_LENT 也走 Shard-Direct 唤醒
```

daemon 侧 [shard_direct_consume.zig](../../zlstack/src/runtime/app/shard_direct_consume.zig) 消费
`SubmitKind.lent_tx`：`buf_index` 被解释为**共享 UMEM 借出 chunk 序号**（非 SHM buffer），
`generation` 放在提交描述符字段中；载荷已由 App 直写在 `chunk[headroom + offset ..]`，
daemon 以 is_inside 直提路径零拷贝提交（省掉 SHM→UMEM 两次 memcpy）。
`ipc/uds/cleanup.zig::quarantineAppLendChunks` 将残留 `app_borrowed`/`retry_queued` 置
`quarantined`，`protocol_owned`/`tx_submitted` 保留至 DMA 完成；`shard_direct_cleanup.zig`
在 App 退出时回收 pending/未消费 lane 描述符（pending copy 归还 SHM buffer，pending lent 按
`app_borrowed` 归还 UMEM chunk）。
每轮数量/字节/时间预算：`tx_submit_budget`（默认 256）/`tx_submit_budget_bytes`（256 KiB）/
`tx_submit_budget_time_us`（200us）。

### 6.3 驱动侧 TX Kick 自适应聚合

[af_xdp/tx_path.zig](../../zlstack/src/backend/af_xdp/tx_path.zig) L287–288 与 L446–447：

```zig
// 自适应 TX kick：小批次 (count <= 2，如握手 SYN-ACK/首包) 立即 kick；大批次累积到 threshold kick
if (count <= 2 or ctx.tx_kick_count >= ctx.tx_kick_threshold) { ... }
```

阈值由 [adaptive_batch.zig](../../zlstack/src/runtime/core/adaptive_batch.zig) L33 动态计算
（轻载立即刷新、重载积攒以降 syscall 率）。
该优化与「分 Shard 无锁 Accept 队列」共同构成 2026-09-30 阶梯压测中 4-App 场景
**20k 档 +72.1% QPS（72,794.64，P50 10.51ms，0 错误）**的主要归因（commit `ace6158`，
dual-host-benchmark.md §19（`zlstack/docs/dual-host-benchmark.md` 当前工作树缺失））。

## 7. Close 路径

| 触发 | 通道 |
|------|------|
| App 主动 `close(conn_id)` | [transfer.zig](../../zlcore/src/backends/zlstack/transfer.zig) L355；单个走 `.close_conn`，批量走 `.close_conn_batch`（`CLOSE_BATCH_MAX = 32`） |
| 生命周期环直投 | `AppControlShm.pushCloseBatch(entries)`，`AppCloseEntry.FLAG_RST = 0x0001` / `FLAG_FIN = 0x0000` |
| daemon 消费 | `closePopBatch` / `acceptPopBatch`（[shm_pool.zig](../../zlstack-abi/src/shm_pool.zig) L1668、L1752） |
| 半关闭/错误信令 | RX 环 `ShmDescriptor.flags` 的 `FIN=1` / `RST=2` / `ERR=4`（不携带载荷） |
| 崩溃遗留 | `close_batch_claimant` 停滞 → `repairCloseBatchClaimant()` 惰性定稿（[05](05-shared-memory-dataplane.md) §9） |

批量 close 的设计动机在 ipc 契约注释里写得很直接：根除 FIN 洪峰下的 UDS 拥塞。

## 8. 外连 / 迁移 / UDP

| 场景 | 消息 | 说明 |
|------|------|------|
| 主动外连 | `.connect_req`（3） | 完成后经 RX 环投递 `FLAG_CONNECTED = 8` 信令 |
| 发送窗口就绪 | RX 信令 `FLAG_SEND_READY = 16` | 纯控制通知，App 侧不读 buffers |
| 零停机接管 | `.handoff_takeover`（11） | daemon 侧 [handoff.zig](../../zlstack/src/ipc/uds/handoff.zig)；App 侧 `handoffTakeover(old_pid, port)`（ipc_client.zig L946） |
| 队列分配 | `.register_worker`（9） | `registerWorker(config) → queue_id`（L759），`unregisterWorker` L809 |
| UDP | `.bind_udp_port`（10）+ `ShmUdpDesc`（32B）+ UDP 子环 | 携带 `src_ip/src_port/dst_port/gso_size` 与 `UdpDescFlags`（CHECKSUM_OK/GSO_SEGMENT/GRO_AGGREGATED/IPV6） |
| Inline TLS | `.set_tls_crypto`（15） | 契约齐备（`zlstack_tls_crypto_info_t` = 80B），**daemon 侧未接线**（[16](16-known-limitations.md) §2） |

## 9. 时序中的三个「反直觉」点

1. **daemon 空转 ≠ 故障**：Idle Mode 是设计（§1）。真正就绪的信号是首个 App 注册后 worker/XSK 建立。
2. **accept 不一定经过 UDS**：控制环命中时完全没有 IPC 往返（§4 层①）。用 `strace` 追 accept 延迟前先确认命中了哪一层。
3. **`send()` 会截断**：单次最多写 `buffer_size`（默认 2048）字节并返回前缀长度，不做内部循环（§6.1）。
   把它当「一次调用写完」的上层代码属于误用。

## 相关页面

- 控制面报文与消息表：[04-控制面：UDS 与管理协议](04-control-plane-ipc.md)
- 环/描述符/零拷贝细节：[05-数据面：共享内存环与零拷贝](05-shared-memory-dataplane.md)
- 驱动后端差异：[07-驱动后端：AF_XDP / DPDK / TAP](07-backend-drivers.md)
- 性能数据来源与口径：[14-性能基准与数据口径](14-performance-baseline.md)

## 编写依据

- daemon 启动：`zlstack/src/main.zig` L143–227（含 L166/L188–190 的按需初始化注释）。
- App 初始化：`zlcore/src/backends/zlstack/ipc_client.zig` L207–373；fd 数量约定 `ipc.zig` L7、L372–374。
- listen/accept：同上 L821–863、L868–946、L1113–1180。
- TX：`zlcore/src/backends/zlstack/transfer.zig`、`shard_direct_tx.zig`、`udp.zig`；
  `zlstack/src/runtime/app/shard_direct_consume.zig`、`shard_direct_cleanup.zig`；
  `zlstack/src/backend/af_xdp/tx_path.zig`；`adaptive_batch.zig`。
- RX pull：`zlstack/src/runtime/app/app_runtime_rx_drain.zig`、`app_runtime_lanes.zig`、`io/rx_spsc_lane.zig`。
- RX 阶段与 Drain：`zlstack/src/runtime/worker/worker_stage.zig` L1–40；
  `zlstack/src/runtime/datapath/rx_ingress.zig` L1–12（模块职责清单）。
- 性能归因：`zlstack/docs/dual-host-benchmark.md` §19（commit `ace6158`）。
