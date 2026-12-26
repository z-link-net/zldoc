# 05 数据面：共享内存环与零拷贝

> **文档状态：CURRENT（2026-12-06 源码核查）**
> 数据面**不走 UDS**：控制面只负责建连与信令，字节流的搬运全部发生在共享大页池的无锁环上。
> 本页给出池几何、区域布局、环的所有权模型、唤醒协议、两条 RX 交付路径与 TX 借出（lend）机制，
> 以及进程崩溃后的环救援字段。契约定义在
> [shm_pool.zig](../../zlstack-abi/src/shm_pool.zig)、[shm_control.zig](../../zlstack-abi/src/shm_control.zig)、
> [ipc.zig](../../zlstack-abi/src/ipc.zig)。

## 1. 池的创建者与路径

实测唯一的池创建点（daemon 侧，App 注册时）：
[zlstack/src/ipc/uds/register.zig](../../zlstack/src/ipc/uds/register.zig) L48–57

```text
openAppShmPool(app_id, control_capacity, control_version, shard_count)
  path = "/dev/hugepages/zlstack_shm_pool_{app_id}"        ← 首选 hugetlbfs
  createExclusiveWithControlCapacityAndShards(path, 65536, 2048, 65536, control_capacity, control_version, shard_count)
      │                                                        │      │     │
      │                                                        │      │     └─ ring_capacity
      │                                                        │      └──────── buffer_size
      │                                                        └─────────────── buffer_count
  on failure → warn + 回退 "/dev/shm/zlstack_shm_pool_{app_id}"（匿名页，功能等价、性能降级）
```

- **creator 恒为 daemon**（末位参数 `is_creator = true`），每个 App 一个独立池，以 `app_id` 命名。
- App 侧**不猜路径**：`RegisterAppResp.hugepage_path` 带回字符串，zlcore 据此 open
  （[ipc_client.zig](../../zlcore/src/backends/zlstack/ipc_client.zig) L303–304）。
- 因此「路径不一致」类故障几乎不可能出现在池上（与 UDS 路径不同，池路径是协商产物）。

## 2. 区域布局（F3：单一权威源）

区域顺序与偏移由 `poolRegionOffsets()` 唯一确定
（[shm_pool.zig](../../zlstack-abi/src/shm_pool.zig) L417–488），creator / consumer / 尺寸公式三处同源，
注释明确写着此前曾手工复刻三处并导致静默漂移，故收敛到该函数：

```text
header → rx_sub_rings → udp_rx_sub_rings → rx_ring → tx_ring → ref_counts
       → free_stack → lend_stack → close_ring → udp_rx_ring → buffers → control_shm
（每段前 alignForward(…, 64)；total_size 最终按 2MB 大页对齐）
```

| 段 | 元素类型 × 数量 | 说明 |
|----|-----------------|------|
| `header` | `ShmPoolHeader` | 魔数 `"ZLSP"` (`0x5A4C5350`)、header version `1`、size `3328B`；`POOL_LAYOUT_VERSION` 当前为 `7`；ABI `ShmPool` opener 拒绝零指纹旧池；zlcore 已改走 `validateMappedPool`；字段 offset 与默认 4 shard 的 `layout_hash=10807942269617648500` 由 `zlstack-abi/src/shm_layout_test.zig` 冻结 |
| `rx_sub_rings` / `udp_rx_sub_rings` | `ShmSubRing × shard_count` | v6 动态 per-shard 子环控制块表（`shard_count` 为 2 的幂、1..=16；旧固定 `[4]` 数组已移除） |
| `rx_ring` / `tx_ring` | `ShmSlot × ring_capacity` | `ShmSlot = { sequence: atomic(u64) align(64), desc: ShmDescriptor }`，sequence 为 Disruptor 式防 ABA/覆盖序列号 |
| `ref_counts` | `atomic(u32) × buffer_count` | Buffer 引用计数（`retainBuffer` / `releaseBuffer`） |
| `free_stack` | `u32 × buffer_count` | 空闲 buffer 索引栈，受 `alloc_lock` 保护 |
| `lend_stack` | `u64 × max_lend_entries` | 借出 chunk 的 Treiber 栈槽；`max_lend_entries = max(buffer_count, MAX_AF_XDP_QUEUES × MAX_LEND_STACK_PER_QUEUE)` |
| `close_ring` | `ShmCloseSlot` × `LIFECYCLE_RING_CAPACITY` | 连接关闭无锁环；accept 统一走 `control_shm`（§4） |
| `udp_rx_ring` | `ShmUdpDesc × (DEFAULT_UDP_SUB_RING_CAPACITY × shard_count)` | UDP 专属描述符环，按实际 shard 数分配 |
| `buffers` | `buffer_count × buffer_size`（默认 65536 × 2048 ≈ 128 MB） | 载荷区 |
| `control_shm` | `AppControlShm` | 生命周期控制环，容量由注册时协商（§4） |

几何常量（全部进入 `layout_hash`）：

```text
MAX_SHM_SHARDS                   = 16     LIFECYCLE_RING_CAPACITY          = 65536
MAX_AF_XDP_QUEUES                = 4      DEFAULT_UDP_SUB_RING_CAPACITY    = 65536
MAX_LEND_STACK_PER_QUEUE         = 16384  POOL_LAYOUT_VERSION              = 7
DEFAULT_SHM_SHARDS               = 4      （旧 createOrOpen 未显式传 shard_count 的兼容默认）
```

## 3. 环的所有权模型

| 环 | 方向 | 模型 | 入口 API |
|----|------|------|----------|
| 总 RX 环 | daemon → App | SPMC（多分片生产、App 多 worker 消费） | `rxPush` / `rxPushShard*` / `drainRxRingForWorker` / `rxPopBatch` |
| Per-Shard RX 子环 ×`shard_count` | daemon shard *i* → App | **SPSC**，每子环带 `drain_lock` + `push_lock` | `rxPushShardDetailed(shard_idx, desc)`（按 `shard_count` 取模）、`rxPushShardBatch` |
| UDP RX 子环 ×`shard_count` | daemon → App（UDP） | SPSC，独立容量与掩码 | `udpPushShard` / `drainUdpSubRingForWorker` / `udpPopBatch` |
| TX 环 | App → daemon | MPSC（App 多线程生产） | `txPush`（L1389）、`txPushBatch`（L1426，CAS 批量预留） |

`ShmSubRing` 结构（L35–40）为 `write_index` / `read_index` / `drain_lock` / `push_lock` 四个 `align(64)` 字段，
即「一个子环四条缓存行」，避免多分片写入时的伪共享。

### 3.1 描述符 `ShmDescriptor`（24 字节）

[ipc.zig](../../zlstack-abi/src/ipc.zig) L57–81：

| 字段 | 类型 | 含义 |
|------|------|------|
| `conn_id` | u64 | 连接 ID（UDP 时携带编码后的远端地址信息） |
| `buf_index` | u32 | 池内 buffer 索引；**置 `FLAG_LENT` 时改义为 UMEM chunk 序号** |
| `offset` | u32 | 载荷在 buffer 内偏移 |
| `len` | u32 | 载荷长度 |
| `flags` | u32 | 见下 |

| 标志 | 值 | 语义 |
|------|-----|------|
| `FIN` | 1 | 对端 FIN |
| `RST` | 2 | 复位 |
| `ERR` | 4 | 错误 |
| `CONNECTED` | 8 | 握手完成（纯信令，经 RX 环投递） |
| `SEND_READY` | 16 | 发送窗口可用（纯信令） |
| `LENT` | 32 | 直写 UMEM 借出块，见 §6 |
| `UDP` | 64 | UDP 数据报 |

> `CONNECTED` / `SEND_READY` 说明：RX 环同时承载**信令与数据**，所以 App 消费端必须先看 flags 再决定是否读 `buffers`。
> `UMEM_HEADROOM = 256`（ipc.zig L84–86）是借出直写时的载荷起始偏移，与 daemon `af_xdp_umem_headroom` 默认值绑定。

## 4. 生命周期控制环 `AppControlShm`

独立于数据环，专门承载 accept / close 风暴，避免与字节流互相阻塞
（[shm_control.zig](../../zlstack-abi/src/shm_control.zig)）：

```text
魔数 "ZLSC" (0x5A4C5343)；abi_version 1 = 固定 32768，2 = 动态 65536 / 131072
能力位 SHM_CAP_DYNAMIC_RING = 1 << 0（在 IPC 协商响应中占独立位段，见 03 §6）
header 段 576 字节（ACCEPT_PAD_HEADER_SIZE），随后 accept_entries[N] + close_entries[N]
```

编译期缓存行断言（L313–327，偏移漂移即编译失败）：

| 偏移 | 字段 | 偏移 | 字段 |
|------|------|------|------|
| 0 | `accept_write_index` | 384 | `app_sleeping_count` |
| 64 | `accept_read_index` | 448 | `daemon_sleeping_flags` |
| 128 | `accept_drop_count` | 512 | `magic` |
| 192 | `close_write_index` | 516 | `abi_version` |
| 256 | `close_read_index` | 520 | `capabilities` |
| 320 | `close_drop_count` | 528 / 532 / 536 | `ring_capacity` / `ring_mask` / `reserved` |

条目布局：`AppAcceptEntry` 强制 128 B（跨 2 条缓存行），`AppCloseEntry` 32 B；
`FLAG_FIN = 0x0000`、`FLAG_RST = 0x0001`。批量 API 为 `pushAcceptBatch` / `popAcceptBatch` /
`pushCloseBatch` / `popCloseBatch`，并有 `getAcceptDepth` / `isAcceptWatermarkHigh(threshold_pct)` 供背压判定。

> **与 UDS 批量消息的关系**：`ACCEPT_BATCH_MAX = 64` / `CLOSE_BATCH_MAX = 32`（控制面，见 [04](04-control-plane-ipc.md) §2.2）
> 与这里的环容量是两回事——前者是「一次 UDS 往返能带多少个 ID」，后者是「跨进程环本身的多深」。
> 分 Shard 无锁 Accept 队列是 2026-09-30 阶梯压测中 4-App 场景 +72.1% QPS 的主要归因项
> （[dual-host-benchmark.md §19](../../zlstack/docs/dual-host-benchmark.md)，见 [14](14-performance-baseline.md)）。

## 5. 唤醒协议：need_wakeup 与睡眠槽

高吞吐下「每次投递都 `write(eventfd)`」会把 CPU 烧在 syscall 上。v7 起 app 睡眠状态迁移到 header 末尾的
独立 cacheline 睡眠槽（[shm_pool_types.zig](../../zlstack-abi/src/shm_pool_types.zig)）：

```text
ShmPoolHeader.flags              : atomic(u32)  DAEMON_SLEEPING=1<<1 / APP_TX_PENDING=1<<18 / DAEMON_WAKE_AWARE=1<<19（兼容位）
ShmPoolHeader.app_sleeping_count : atomic(u32)  v6 睡眠计数（v7 deprecated，保留 offset）
ShmPoolHeader.app_sleep_slots[17]: ShmSleepSlot × 17（v7；每槽 64B：0..15=app worker，16=global 兼容槽）
```

- App worker **进入阻塞 `epoll_wait` 前**对自身槽位 `store(1, .seq_cst)`，醒来 `store(0, .seq_cst)`
  （[shm.zig](../../zlcore/src/backends/zlstack/shm.zig) `markAppSleeping` / `clearAppSleeping`）：
  写侧只触碰自身独占 cacheline，无 `header.flags` 的 fetchOr/fetchAnd，也无
  `app_sleeping_count` 的 fetchAdd/fetchSub。
- daemon 投递前判定 `appIsAwake(app) = 全部 worker 槽位（及全局槽）为 0`
  （[state.zig](../../zlstack/src/ipc/uds/state.zig)）：**仅当全部 worker 都在忙轮询**才跳过 `write(eventfd)`；
  任一 worker 睡眠则必须写唤醒。
- App 侧另有双检：置位后再确认 RX 环无待消费数据才真正入睡，避免「置位后立刻有包」的丢唤醒。
- 头未映射时 `appIsSleeping()` 保守返回 true（宁可多唤醒）。
- 历史演进：单 bit 会被先醒来的 worker 清除，导致仍在睡眠的 worker 漏唤醒；v6 改用
  `app_sleeping_count` 计数，v7 用 per-worker 独占槽位同时保留多 worker 语义并消除共享行 RMW。
- **per-worker 睡眠槽与定向唤醒（Stage3-①）**：daemon 的
  `appIsAwakeForShard(shard_idx)` 按 `target_worker = (shard_idx % shard_count) % worker_count`
  （`App.workerRxTargetIndex`）查对应 worker 槽位（并先查 global 兼容槽），前提不满足时回退全局
  `appIsAwake`。`flags` 上旧 per-worker 睡眠位与 `APP_WORKER_SLEEPING_MASK` 常量仅保留兼容，不再写入。
- **per-worker RX eventfd**：`RegisterAppReq.requested_abi_version >= 4` 时 daemon 为每个 app
  worker 创建独立 eventfd，随 `register_app` 响应 `[rx_efd, tx_efd, worker0..N-1]` 下发并回置
  `NEG_CAP_WORKER_RX_EFD`（bit34）。RX 数据面唤醒（`app_context_rx_drain`、terminal/direct-shm、
  completion_scan、retry traffic_retry 归一化）按 `App.rxEfdForShard(shard_idx)` 只写归属 worker
  的 efd，消除共享 `app_rx_eventfd` 在全部 worker epoll 上的惊群；控制面（accept 等）继续写共享
  `app.rx_efd`，共享 fd 仍注册在各 worker epoll 作回退。app 侧 worker w 仅把 `worker_w` 的 efd
  加入自己的 epoll；旧 daemon（无能力位）自动回退共享通道。

> 已知冗余：`SHM_FLAG_APP_SLEEPING` / `SHM_FLAG_DAEMON_SLEEPING` 在
> [zlcore/src/backends/zlstack/shm.zig](../../zlcore/src/backends/zlstack/shm.zig) L11–12 各自再定义了一次，
> 而 `ShmPoolHeader` 本身是直接 import ABI 类型（同文件 L9 注释说明理由：尺寸相等不足以证明偏移一致）。
> 判定逻辑也各有一份（daemon `appIsAwake` vs app `appIsSleeping`）。登记于 [16](16-known-limitations.md) §4。

## 6. RX 交付：**两条路径并存**

> ⚠️ 早期审计文档（已删除）把「zlink 引擎 → App」结论为「恒拷贝」。
> 该结论已**过时**：当前源码同时存在采纳路径与拷贝路径，且采纳路径是默认姿态。

### 6.1 投递侧：直投 vs 经 worker 冲刷

| 路径 | 代码 | 行为 |
|------|------|------|
| **直投** | [shm_forward.zig](../../zlstack/src/ipc/uds/shm_forward.zig) L222 `tryDirectDelivery()` | 绕过 MPSC/UDS worker，直接 `rxPushShardDetailed(shard_idx, item.desc)` 写入目标 shard 的 SPSC 子环；`appIsAwake` 为真时跳过 eventfd 写（L245） |
| **冲刷** | [delivery_flush.zig](../../zlstack/src/ipc/uds/delivery_flush.zig) L258 | worker 批量冲刷时同样用 `appIsAwake` 决定是否唤醒 |
| **拷贝交付** | [completion_scan.zig](../../zlstack/src/ipc/uds/completion_scan.zig) L75–102 | `allocBuffer()` → `getBufferSlice(buf_idx)` → `@memcpy(dst[0..payload.len], payload)`；含 `runtimePacketPayload` 校验，失败即 `releaseBuffer` 回滚 |

即：**描述符层面永远零拷贝**（环上传的是 24 B 描述符），差别在于**载荷是否被复制进池 buffer**。

### 6.2 引擎侧：typed-RX 采纳 vs 池克隆

[config.zig](../../zlstack/src/config.zig) L108–120 的默认值：

```zig
zero_copy:          bool = true,
typed_rx_zero_copy: bool = true,   // L114，注释：Zero-copy (true) is the default production posture
tx_zero_copy_mode:  TxZeroCopyMode = .auto,
lend_high_watermark: u32 = 75,
lend_low_watermark:  u32 = 25,
```

裁决在 [app_runtime.zig](../../zlstack/src/runtime/app/app_runtime.zig) L112–141 `rxCargo()`：

```text
若 cfg.typed_rx_zero_copy
   且 packet.free_cb != null
   且 packet.completion_cb == physicalRxCallbackRegistrationMarker
 → 采纳物理缓冲区：直接返回该 packet，adopted = true，rx_adoptions += 1     ← 零拷贝
否则
 → engine.pool.alloc(...) 分配克隆 + @memcpy，adopted = false                ← 拷贝回退
   越界校验失败则 error.InvalidLease（调用方按 OOM/InvalidLease 既有回滚处理）
```

关键事实：**采纳条件包含一个运行时标记**（物理 reclaim 回调注册标记）。
只有真正从 AF_XDP claim 路径上来的缓冲区带该标记；TAP / 模拟 / 预置测试包**不带**，
因此自动落到拷贝路径。代码注释亦声明：在硬件门禁验证 deferred-reclaim 记账之前，采纳由 `typed_rx_zero_copy` 旋钮控制。
环境变量 `ZLSTACK_TYPED_RX_ZERO_COPY` 可覆盖（config.zig L1205）。

## 7. TX 零拷贝：Direct UMEM Chunk Lending

设计意图（[shm_pool.zig](../../zlstack-abi/src/shm_pool.zig) L117–122 注释）：
daemon 把一小批 UMEM chunk 借给 App，App **直接写入共享 UMEM 映射**，回一个带 `FLAG_LENT` 的描述符，
daemon 零拷贝提交到 NIC——省掉「App 池 → UMEM」这一跳拷贝。

### 7.1 借出区几何与栈

| 字段 | 含义 |
|------|------|
| `lend_free_head` | Treiber 栈顶，`packHead(tag:u32, chunk:u32)`；`tag` 为防 ABA 版本号，`chunk == INVALID_CHUNK_U32` 表示栈空 |
| `lend_chunk_base` / `lend_chunk_count` | 借出区在 UMEM 中的 chunk 范围 |
| `umem_chunk_size`（4 KB）/ `umem_size` | App 侧据此算直写地址并校验不越界 |
| `lend_queues[MAX_AF_XDP_QUEUES]` | **Per-Queue 独立借出池**：`{ chunk_base, chunk_count, free_count: atomic(u32), free_head }`；`free_count` 由原 `_pad` 复用而来，extern 布局未变（L210–218） |

栈链接存于池内 `lend_stack` 区（每 chunk 一个 u32 槽位）。API：
`lendAcquireChunk` / `lendAcquireChunkForQueue` / `lendReturnChunk` / `lendReturnChunkForQueue` /
`lendInitStack` / `resetLendPool`（[shm_pool_lend.zig](../../zlstack-abi/src/shm_pool_lend.zig)）。

### 7.2 只在 AF_XDP 生效

[register.zig](../../zlstack/src/ipc/uds/register.zig) L66–84 `configureAppLendRing`：

```text
if (global.backend != .af_xdp):
    lend_chunk_base = 0; lend_chunk_count = 0; umem_chunk_size = 0; umem_size = 0; return   ← 无借出池
else:
    lend_chunk_base = 0
    lend_chunk_count = config.af_xdp_lend_chunks          (默认 4096, config.zig L306)
    umem_chunk_size  = UMEM_CHUNK_SIZE
    umem_size        = 0                                   ← daemon 侧真实值在 af_xdp init 后回填
    lendInitStack()
```

App 要真正直写，还需 daemon 通过 `share_umem`（IPC 消息类型 14）把 UMEM memfd 传过来并 mmap
（[04](04-control-plane-ipc.md) §2.1；App 侧说明见 [shm.zig](../../zlcore/src/backends/zlstack/shm.zig) L512）。

### 7.3 Lend Arbiter：双水位迟滞

[lend_arbiter.zig](../../zlstack/src/io/lend_arbiter.zig)（设计文档
`zlstack/docs/2026-10-03-umem-zero-copy-hybrid-design.md` §3.1–3.2 / §4）：

- 判定：`free ≥ high` → `zero_copy`；`free ≤ low` → `copy`；区间内**保持当前模式**（迟滞，防抖动）。
- 水位为百分比换算的绝对值：默认 `75%` / `25%`，`lend_count = 4096` 时即 high=3072 / low=1024。
- 发布：u8 原子写 `ShmPoolHeader.lend_tx_mode`（**单写多读**，daemon 写 release / App 读 acquire）；
  `LendTxMode = { copy = 0, zero_copy = 1 }`，初值 `copy`（保守）。
- 守卫：`active = (config.tx_zero_copy_mode == .auto)`（[af_xdp/main.zig](../../zlstack/src/backend/af_xdp/main.zig) L586）；
  `forced_off` / 旧 App / 无借出池 → 恒 `copy`。旧版 App 不感知该字段，行为**等同 `forced_off`**（版本守卫天然安全）。
- 守恒不变量：池耗尽或 `lend_count == 0` 时**绝不**发布 `zero_copy`。
- 计数由 owner worker 独占 mutate（无锁），`onLendAcquired*` 用饱和递减 `-|=`；`switches` 为观测指标。
- 配置合法性 fail-closed：`low >= high`、`high > 100`、`low == 0` 均告警并回退 75/25（[config.zig](../../zlstack/src/config.zig) L1458–1466）。

## 8. 租约（Lease）与引用计数

[lease.zig](../../zlstack-abi/src/lease.zig)：

```text
LeaseId (u64) = generation(15b, bit63 保护位) | worker_id(16b) | slot_index(32b)
INVALID_LEASE_ID = 0；slot 0 且 gen/worker 均 0 时置最高位保护，避免与哨兵撞值
BufFlags: FIN=1<<0  RST=1<<1  LENT_UMEM=1<<2  PUSH_NOW=1<<3（NODELAY 立即 flush）
```

generation 自增用于消灭「晚到的重复归还在槽位复用后误消费新租约」的 ABA。
池侧另有 `ref_counts` 区配合 `retainBuffer` / `releaseBuffer`（多描述符共享同一 buffer 时不提前归还）。
`SlabClass` 提供 512B / 2KB / 8KB / 64KB 分级分配（`allocSlabWithWatermark`，shm_pool.zig L303–320、L990–1003）。
SDK 侧的租约封装见 [11](11-sdk-and-cli-toolchain.md)。

## 9. 崩溃救援：环不能被死进程冻结

无锁环的固有失败模式是「生产者 CAS 预留后进程死亡 → 消费者永停在空洞前」。
池头为此加了三个 `align(64)` 身份字段（append-only）：

| 字段 | 用途 | 救援入口 |
|------|------|----------|
| `alloc_lock_holder` | `encodeLockHolder(pid)`：高 32 位存 pid，空闲为 0 | `breakStuckPoolLocks()` L952、`poolLockHolderPid()` L967 |
| `tx_batch_claimant` | TX 批量预留者 pid；崩溃留下「已 claim 未发布」的死槽 | `repairTxBatchClaimant()` L1487 |
| `close_batch_claimant` | Close 环同构问题（FIN 洪峰下更频繁），独立缓存行避免与 TX claimant 伪共享 | `repairCloseBatchClaimant()` L1528 |
| （子环锁） | `ShmSubRing.drain_lock` / `push_lock` 卡死 | `breakStuckShardLocks()` L978 |

存活判定用 `kill(pid, 0)` 的原系统调用（`processIsAlive` L236–246）：`ESRCH` = 已死；
`EPERM` 及其它 = **保守判存活**；`pid <= 0` 视为无主。
注释明确记下局限：**PID 复用窗口内会保守判存活**（不损坏数据，但需 supervisor 人工 `breakStuck*` 兜底）。
修复模式是「任意观察到停滞且确认 claimant 已死的进程**惰性定稿**」，不依赖专用守护线程。

## 10. 防漂移：`layout_hash`

`computeLayoutHashForShards(shard_count)`（FNV-1a 64；`computeLayoutHash()` 为默认 4 shard 兼容入口）
折叠：`POOL_LAYOUT_VERSION`、`MAX_SHM_SHARDS`、实际 `shard_count`、`MAX_AF_XDP_QUEUES`、
`MAX_LEND_STACK_PER_QUEUE`、`LIFECYCLE_RING_CAPACITY`、`DEFAULT_UDP_SUB_RING_CAPACITY`、
`@sizeOf`/`@alignOf(ShmPoolHeader)` 及一批布局敏感类型。区域偏移由
`checkedPoolRegionOffsetsWithShards(..., shard_count)` 唯一计算。

- creator 初始化时写入 `header.layout_hash`；
- `ShmPool.validateMappedPool` 加载后比对 magic、version、`layout_hash`、`pool_size`、
  ring 参数与控制环头，任一不匹配即**拒绝映射**；
- 该方法也拒绝零指纹；zlcore 的 `mapRegisteredPool` 已调用它，因此 daemon/app
  二进制几何不一致会 fail-closed。迁移顺序见
  [ABI 迁移指南](../../zlstack-abi/docs/wiki/09-versioning-migration.md)。

## 11. 背压与可观测

| 机制 | 位置 |
|------|------|
| Buffer 分配水位 | `allocBufferWithWatermark(allow_critical)` L847、`getWatermark() → WatermarkLevel.isBackpressure()` L842–852 |
| Accept 环高水位 | `AppControlShm.isAcceptWatermarkHigh(threshold_pct)`（shm_control L187） |
| 环占用查询 | `rxRingOccupancy()` L1195、`udpRingOccupancy()` L1308 |
| 丢包计数 | `accept_drop_count` / `close_drop_count`（控制环头） |
| RX 兜底回收 | `forceReclaimRxSlot()` L1208（池 OOM 时强制腾槽，App 侧对应 OOM 环处理） |
| Session 统计暴露 | 池头 4 个 u64：`session_lookup_hits / misses / inserts / evictions`，daemon 每秒快照写入、App 只读 |
| Lend 模式与开关计数 | `lend_tx_mode` + `LendArbiter.switches` |
| Prometheus | `zlstack_shm_lend_chunks_total / _free / _used` 等（[mgmt_writer.zig](../../zlstack/src/observability/mgmt_writer.zig) L972–976） |

## 相关页面

- 控制面如何建立这些环：[04-控制面：UDS 与管理协议](04-control-plane-ipc.md)
- 一次收发的完整时序：[06-端到端调用时序](06-end-to-end-flows.md)
- UMEM/XSK 四环与驱动：[07-驱动后端：AF_XDP / DPDK / TAP](07-backend-drivers.md)
- 数据面相关限制与风险：[16-生态级已知限制](16-known-limitations.md)

## 编写依据

- 池创建参数与 hugetlbfs 回退：`zlstack/src/ipc/uds/register.zig` L48–57（`createOrOpenWithControlCapacity(path, 65536, 2048, 65536, …)`）。
- 区域顺序与常量：`zlstack-abi/src/shm_pool.zig`；旧 `LEGACY_HEADER_SIZE` 与池内 accept ring 已删除。
- 唤醒协议：`shm_pool.zig` L96–115；`zlcore/src/backends/zlstack/shm.zig` L11–40；`zlstack/src/ipc/uds/state.zig` L795–803。
- 双路径交付：`zlstack/src/ipc/uds/shm_forward.zig` L222/L245、`completion_scan.zig` L75–102、
  `delivery_flush.zig` L258、`zlstack/src/runtime/app/app_runtime.zig` L112–141。
- 零拷贝配置默认值：`zlstack/src/config.zig` L108–120、L306、L1205、L1458–1466。
- Lend：`shm_pool_lend.zig`、`zlstack/src/io/lend_arbiter.zig` 头部注释与 L38–60、
  `zlstack/src/backend/af_xdp/main.zig` L578–596。
- 崩溃救援：`shm_pool.zig` L167–186、L236–246、L952–988、L1487–1564。
- `layout_hash`：`shm_pool.zig` L249–270、L621–666、L758–760。
