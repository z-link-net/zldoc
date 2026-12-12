# 07 驱动后端：AF_XDP / DPDK / TAP

> **文档状态：CURRENT（2026-12-11 源码核查；DPDK 实测口径见 §5）**
> 三个后端都在 [zlstack/src/backend/](../../zlstack/src/backend) 内（**不是独立仓库**），
> 共用同一个 `BackendOps` 契约，由 [select.zig](../../zlstack/src/backend/select.zig) 按 `BackendKind` 路由。
> 单后端的逐参数细节以 [zlstack Wiki 05/06](../../zlstack/docs/wiki/Home.md) 为准；
> 本页给出**跨后端对比**、选型矩阵与真实接线状态。

## 1. 统一契约

[trait.zig](../../zlstack/src/backend/trait.zig)：

```zig
pub const BackendKind = enum { tap, af_xdp, dpdk };

pub const BackendOps = struct {
    init, deinit,                      // 必填
    send, recv, sendBatch, recvBatch,  // 必填（字节拷贝语义）
    recvBatchPkt, sendBatchPkt,        // 可选，指针形式 = 零拷贝路径，默认 null
    flushTxKick, processCompletions,   // 可选；后者防 TX completion 堆积挂死
    poll, selectQueue, stats,
};
```

`processCompletions` 注释写明了它存在的原因：busy-poll 循环中必须定期回收
XSK completion ring，否则「TX completion 堆积导致系统挂死」。
`selectQueue` 用于多线程选择队列上下文，单上下文后端可留空。

**初始化是 fail-closed 的**（[bootstrap.zig](../../zlstack/src/runtime/core/bootstrap.zig) L135–143）：

```zig
fn bootInitBackend(cfg) BackendOps {
    var backend = backend_select.select(cfg.backend);
    backend.init() catch |err| {
        std.log.err("CONTRACT: backend '{s}' init failed: {any}. Exiting.", .{...});
        std.process.exit(1);      // ← 不降级、不回退 TAP
    };
    return backend;
}
```

这条与 `trait.zig` L25 的注释「CONTRACT 架构：后端要么初始化成功，要么失败退出」呼应：
**没有自动回退机制**。配置 `af_xdp` 但驱动不支持，结果是 daemon 退出，而不是悄悄改用 TAP。

## 2. 编译期单态化引擎（P2）与其真实接线状态

[engine.zig](../../zlstack/src/backend/engine.zig) 头部自述目标：
「通过 Zig comptime 消除一切间接函数调用 (`call [rax]`)，使驱动方法在编译期被彻底内联进 Worker 核心事件循环」。

```zig
pub fn NicQueueEngine(comptime DriverImpl: type) type   // rxBurst / txBurst / refillSlots
                                                    // reapTxCompletions / flushTx / getSlice(,Const)
```

已有两份驱动实现满足该契约：

| 实现 | 文件 | 自述 |
|------|------|------|
| `AfXdpEngineDriver` | [af_xdp/engine_driver.zig](../../zlstack/src/backend/af_xdp/engine_driver.zig) | `rxBurst` 直接把 XSK RX Ring 描述符映射为 `PacketDesc`（0 拷贝）；`txBurst` 直接把 `slot_id` 写 XSK TX Ring；`refillSlots` 注入 Fill Ring；`reapTxCompletions` 回收 Completion Ring |
| `DpdkEngineDriver` | [dpdk/engine_driver.zig](../../zlstack/src/backend/dpdk/engine_driver.zig) | 含 `MAX_SLOTS` 空闲槽位生命周期管理 |

> ⚠️ **必须如实登记的现状**：`NicQueueEngine(...)` 的**单态化实例目前只出现在**
> [unified_driver_test.zig](../../zlstack/src/backend/unified_driver_test.zig)（L16、L25）。
> 生产热路径走的是 `BackendOps` 虚表：IO 入站调用 `backend.recvBatchPkt`
> （[rx_ingress.zig](../../zlstack/src/runtime/datapath/rx_ingress.zig) L885），
> 后端来源是 `backend_select.select(...)`（bootstrap.zig L138）。
> 即：**P2 统一驱动层已完成契约与实现，但尚未替换运行期 vtable 路径**。
> 登记于 [16-生态级已知限制](16-known-limitations.md) §3。

## 3. 硬件适配矩阵（生产选型依据）

[select.zig](../../zlstack/src/backend/select.zig) L21–66 内建 `HARDWARE_MATRIX`，共 **14 条**驱动条目，
分 6 个 `HardwareTier`：`tier1_af_xdp_zerocopy` / `tier2_af_xdp_copy` / `tier3_af_xdp_generic` /
`dpdk_bypass` / `virtual_tap` / `unknown`。

| 驱动 | Tier | 推荐后端 | 说明（源码 description 摘要） |
|------|------|----------|-------------------------------|
| `ixgbe` | 1 | af_xdp | Intel 10GbE（82599/X540/X550），AF_XDP 硬件零拷贝 + DPDK |
| `i40e` | 1 | af_xdp | Intel 40GbE（X710/XL710） |
| `ice` | 1 | af_xdp | Intel 100GbE（E810），完整零拷贝 + DPDK |
| `igb` | 1 | af_xdp | Intel 1GbE（I350/82575） |
| `mlx5_core` | 1 | af_xdp | Mellanox ConnectX-4/5/6/7，原生硬件 UMEM 零拷贝 |
| `nfp` | 1 | af_xdp | Netronome SmartNIC |
| `vfio-pci` | dpdk_bypass | **dpdk** | IOMMU 零拷贝旁路，DPDK 首选 |
| `uio_pci_generic` | dpdk_bypass | **dpdk** | DPDK 备选用户态驱动 |
| `igb_uio` | dpdk_bypass | **dpdk** | DPDK 经典旁路模块 |
| `virtio_net` | 2 | af_xdp | KVM VirtIO，仅 XDP_COPY；极限吞吐建议切 DPDK |
| `veth` | 2 | af_xdp | 容器互通，仅 XDP_COPY |
| `bnxt_en` | 2 | af_xdp | Broadcom NetXtreme-E |
| `r8169` | 2 | af_xdp | Realtek 桌面千兆，仅 XDP_COPY |
| `tun` | virtual_tap | **tap** | 开发调试与集成测试 |

未命中矩阵的驱动返回 `unknown` + 推荐 `af_xdp`（L69–78），即**默认尝试 AF_XDP，无零拷贝再评估 DPDK**。
该矩阵有对应单测（L86–120，覆盖 Tier1/Tier2/DPDK/unknown 四类断言）。

> `tier3_af_xdp_generic`（Generic/SKB 模式）在枚举里已定义，但矩阵中**没有任何驱动映射到它**——
> 属于预留档位，登记于 [16](16-known-limitations.md) §4。

## 4. AF_XDP 后端（生产主路径）

实现目录 [af_xdp/](../../zlstack/src/backend/af_xdp)（23 个文件）。

### 4.1 UMEM 与几何

[umem.zig](../../zlstack/src/backend/af_xdp/umem.zig) L30–45：

```text
UMEM_CHUNK_SIZE  = 4096        UMEM_CHUNK_SHIFT = 12        UMEM_CHUNK_MASK = 4095
TX_BATCH_SIZE    = 32768       RX_MAX_CHUNKS（Fill Ring 上限）= 65536
MFD_HUGETLB      = 0x0004      MFD_HUGE_2MB / MFD_HUGE_1GB   ← memfd 大页标志
```

| 配置项 | 默认 | 说明（[config.zig](../../zlstack/src/config.zig) L234–306） |
|--------|------|--------------------------------------------------------------|
| `af_xdp_iface` | `null` | 接口名，必填 |
| `af_xdp_queue` / `af_xdp_queue_count` | 0 / 1 | 起始队列与队列数 |
| `af_xdp_umem_bytes` | 64 MiB | UMEM 总量 |
| `af_xdp_rx_entries` / `tx_entries` | 2048 / 2048 | RX/TX 环 |
| `af_xdp_fill_entries` / `comp_entries` | 4096 / 4096 | Fill / Completion 环 |
| `af_xdp_umem_headroom` | **256** | 与 ABI `UMEM_HEADROOM` 绑定（[05](05-shared-memory-dataplane.md) §3.1） |
| `af_xdp_hugepages` | `true` | UMEM 用大页 |
| `af_xdp_lend_chunks` | 4096 | 借出池（4KB×N）；**0 = 关闭零拷贝 TX lend，全部回退拷贝**。注释：chunk 从 queue-0 UMEM 顶端划出，位于 RX/TX 区之外，故借出块永不会被回收进 Fill Ring |
| `af_xdp_tx_kick_threshold` | 32 | 批量 kick 阈值 |
| `af_xdp_zc_policy` | `.prefer` | 见 §4.2 |
| `af_xdp_use_need_wakeup` | **`false`** | XSK need_wakeup 开关（与 SHM 侧 need_wakeup 是两回事，见 [05](05-shared-memory-dataplane.md) §5） |
| `af_xdp_software_rss` | `true` | 软件 RSS 分流 |
| `af_xdp_disable_checksum` | `true` | 关闭硬件 checksum 卸载 |
| `af_xdp_sim` / `fake_xsk` / `try_xsk` / `bind_try` | 全 `false` | 无真实硬件的模拟/探测档位 |
| `af_xdp_pin_cores` | `true` | worker 绑核 |
| `af_xdp_mode` | `null` | 加载器模式 `"plugin"` 或 `"standalone"` |
| `{xskmap,portsmap,port_owners}_pin` | `null` | BPF map 钉在 bpffs 的路径 |

### 4.2 零拷贝绑定策略（三档，唯一有 fail-closed 语义的一档）

```text
require    → 强制 XDP_ZEROCOPY；绑定失败（EBUSY/EOPNOTSUPP）时拒绝回退，写原因并退出（fail-closed）
prefer     → 先试 ZEROCOPY，失败 warn 后改 XDP_COPY          ← 默认
allow_copy → 直接允许/使用 XDP_COPY
```

代码落点：flag 计算 [config_helpers.zig](../../zlstack/src/backend/af_xdp/config_helpers.zig) L35–40
（`require` 强制置位；否则 `zero_copy=true` 且两 flag 均未设时默认尝试 ZEROCOPY）；
绑定与回退 [real_mode_helpers.zig](../../zlstack/src/backend/af_xdp/real_mode_helpers.zig) L93–123
（失败时 `writeReason("af_xdp_zc_policy=require but driver failed ZeroCopy bind")`；
成功且带 ZEROCOPY flag 时日志 `SUCCESS [XDP_ZEROCOPY: active]`）。

启动前的驱动核验入口（main.zig L101–102）会打印
`Interface '<if>' driver '<name>' verified (Tier 1 Native AF_XDP ZeroCopy supported)` + `XDP_ZEROCOPY: active`。

### 4.3 BPF/XDP 程序

预编译产物在仓内 [zlstack/bpf/](../../zlstack/bpf)：

```text
bpf/build_bpf.sh
bpf/af_xdp/{plugin_af_xdp.c, plugin_af_xdp.o, xdp.o, xdp_af_xdp.c}
bpf/xdp_af_xdp/{xdp_af_xdp.c, xdp_af_xdp.o}
```

[af_xdp/bpf.zig](../../zlstack/src/backend/af_xdp/bpf.zig) 直接以 `bpf()` 系统调用操作 map
（`BPF_MAP_LOOKUP/UPDATE/DELETE/GET_NEXT_KEY`、`BPF_OBJ_GET/PIN`），
并定义跨进程端口所有权结构 `PortOwnerState { pid, generation, listen_refs, explicit_refs, protocol_mask }`
——端口占用与热接管（`.handoff_takeover`）的正确性依赖这张 map。

### 4.4 TX Kick 自适应聚合

[tx_path.zig](../../zlstack/src/backend/af_xdp/tx_path.zig) L287–288 与 L446–447（两处对称）：

```zig
// 自适应 TX kick：小批次 (count <= 2，如握手 SYN-ACK/首包) 立即 kick；大批次累积到 threshold kick
if (count <= 2 or ctx.tx_kick_count >= ctx.tx_kick_threshold) { ... }
```

`count <= 2` 的取舍是为了**尾延迟**：握手与首包不等批量。阈值由
[adaptive_batch.zig](../../zlstack/src/runtime/core/adaptive_batch.zig) 动态计算。

## 5. DPDK 后端（已实现，硬件路径待验证）

目录 [dpdk/](../../zlstack/src/backend/dpdk)（16 个 `.zig` + `dpdk_import.h` + `dummy.c`）。

**默认走虚拟设备而非原生 PMD**（[config.zig](../../zlstack/src/config.zig) L285–297）：
`dpdk_use_vdev = true`、`dpdk_vdev_type = "af_packet"`。

[init.zig](../../zlstack/src/backend/dpdk/init.zig) L38–62 构造 EAL `--vdev` 参数：

```text
af_packet   → net_af_packet0,iface=<if>,qpairs=<max(queue_count,1)>,framesz=2048,
              framecnt=16384,blocksz=262144,qdisc_bypass=1
virtio_user → net_virtio_user0,path=/dev/vhost-net,queues=1
非 vdev     → 用 port_name（eth0）作为 --file-prefix 类参数交给原生 PMD
```

其余：`dpdk_mempool_size = 8192`、`dpdk_use_hugepages = true`、`dpdk_auto_detect = true`、
`dpdk_port = "eth0"` / `dpdk_interface = "ens18"`。
`queue.zig` 的注释记下一条实操约束：net_af_packet PMD 下 **TX ring 必须足够大，否则会锁死**。

**构建门禁**：只有 `-Dbackend=dpdk` 才链接 libdpdk
（[zlstack/build.zig](../../zlstack/build.zig) L135–183、L10–13 的 `linkSystemLibrary("dpdk")` +
`addIncludePath` + `dummy.c`），默认 `tap` 路径根本不编译 DPDK 源码。
CI 第 4 阶段跑 `scripts/gate/check_dpdk_compile.sh`：无 libdpdk 时显式 `SKIP`，
`--require-dpdk` 升级为硬失败（[AGENTS.md](../../zlstack/AGENTS.md) L55，见 [13](13-build-test-gates.md)）。

DPDK 的定性分两层：**af_packet vdev 是默认/可回退路径**；**原生硬件 PMD（`net_ixgbe` + `vfio-pci`）
已在 2026-10-28 的双机实录中跑通**，但仍属实验性，`BackendOps` 能力面窄于 AF_XDP
（[07b](07b-backend-selection.md) §6.2、[16](16-known-limitations.md) §2.4）。

## 6. TAP 后端（内存环模拟，不是真 TAP 设备）

[tap.zig](../../zlstack/src/backend/tap.zig) 首行自述：
「提供**基于内存环的 TAP 设备模拟**，用于注入和捕获数据包」。实测证据：

```text
var rx_inject  = ring.ByteRing(2 * 1024 * 1024){};   // L64  注入方向 2MB
var tx_capture = ring.ByteRing(512 * 1024){};        // L66  捕获方向 512KB
```

- 全文件**不含** `/dev/net/tun`、`TUNSETIFF`、`IFF_TAP` 任何一处；
- `tap.ops` 只实现 `init/deinit/send/recv/sendBatch/recvBatch/poll/stats`，
  **不实现**任何可选零拷贝槽位（`recvBatchPkt`/`sendBatchPkt`/`flushTxKick`/`processCompletions`/`selectQueue` 全为 null）；
- 定位（源码 + [zlstack Wiki 06](../../zlstack/docs/wiki/06-backend-tap-dpdk.md)）：
  `zig build test` / `builtin.is_test` 下的默认后端，
  以及 `ZLSTACK_BACKEND=tap` 类 bench 的运行底座；
- 测试注入/捕获 API：`injectRx` / `injectBatchTestRx` / `readTx` /
  `pendingInjectedRx` / `pendingCapturedTx` / `copyRecentRx` / `copyRecentTx`，
  背后是最近 8 帧的 `DebugFrameSummary` 环（ether_type/ip_proto/五元组/tcp_flags/payload_len）。

> **容易混淆的点**：真正的 `/dev/net/tun` 只出现在观测模块
> [observability/tap_mirror.zig](../../zlstack/src/observability/tap_mirror.zig) L84–106
> （`IFF_TAP | IFF_NO_PI` + `TUNSETIFF`，用于抓包镜像输出），与 `BackendKind.tap` 无关。
> 前者是「把包复制一份给 tcpdump 看」，后者是「不碰网卡的收发替身」。

## 7. 跨后端对比总表

| 维度 | AF_XDP | DPDK | TAP |
|------|--------|------|-----|
| 是否碰真实网卡 | 是（XDP 程序 + XSK） | 是（af_packet vdev 为默认/回退；原生 PMD 已实测，见 §5） | 否 |
| 零拷贝 | UMEM + chunk lend + `XDP_ZEROCOPY`（三档策略） | 大页 + mbuf | 无（可选 vtable 全未实现） |
| UMEM/缓冲 | 4KB chunk，headroom 256，默认 64MiB 大页 | `framesz=2048`, `framecnt=16384`, `blocksz=262144`；mempool 8192 | 2MB / 512KB 内存环 |
| 队列上限 | `MAX_AF_XDP_QUEUES = 4`（ABI 侧借出池维度）；`IoPlane.MAX_PHYSICAL_QUEUES = 64` | `dpdk_queue_count = 1` | 单环 |
| 额外依赖 | bpffs、大页、支持 XDP 的驱动 | libdpdk + EAL + 大页 | 无 |
| 构建 | 默认可选 | 仅 `-Dbackend=dpdk` 链接 | 默认 |
| 主要用途 | 生产 | 旁路评估 / 与 AF_XDP 对比压测 | 单元/集成测试、无硬件 CI |
| 单后端文档 | [zlstack Wiki 05](../../zlstack/docs/wiki/Home.md) | [zlstack Wiki 06](../../zlstack/docs/wiki/06-backend-tap-dpdk.md) | 同左 §一 |

## 8. 选后端的实操判断

1. 先查驱动是否在 §3 矩阵：`ethtool -i <iface> | grep driver`。
   Tier 1 → AF_XDP；`vfio-pci`/`igb_uio` → DPDK；`tun`/无硬件 → TAP。
2. 生产要求「必须真零拷贝、不允许静默降级」→ `af_xdp_zc_policy = require`（fail-closed 是唯一硬保证档位）。
3. 需要零拷贝 TX（省掉 SHM→UMEM 两跳 memcpy）→ 保持 `af_xdp_lend_chunks > 0`，
   且 App 必须成功完成 `share_umem`；否则 `sendLent` 会**逐条件回退** `send()`
   （见 [06](06-end-to-end-flows.md) §6.2）。
4. 压测对比口径必须固定：同一协议矩阵、同一端口物理隔离方案
   （[dual-host-benchmark.md §20](../../zlstack/docs/dual-host-benchmark.md)，见 [14](14-performance-baseline.md)）。

## 相关页面

- [06-端到端调用时序](06-end-to-end-flows.md)（RX/TX 链路中后端的落位）
- [05-数据面：共享内存环与零拷贝](05-shared-memory-dataplane.md)（UMEM 借出与 App 侧协同）
- [07b-DPDK 与 AF_XDP 后端对比与选型](07b-backend-selection.md)
- [16-生态级已知限制](16-known-limitations.md) §3（未接线与待验证项）

## 编写依据

- 契约与 fail-closed：`backend/trait.zig` L18–75、`runtime/core/bootstrap.zig` L135–160。
- 单态化引擎：`backend/engine.zig` L1–60、`af_xdp/engine_driver.zig` L1–35、
  `backend/unified_driver_test.zig` L11–45（唯一实例化点）。
- 矩阵：`backend/select.zig` L21–120（条目数复现：`grep -c 'driver_name = "' zlstack/src/backend/select.zig` → 14）。
- AF_XDP：`af_xdp/umem.zig` L30–45、`config_helpers.zig` L35–40、`real_mode_helpers.zig` L93–123、
  `tx_path.zig` L287–288/L446–447、`bpf.zig` L1–30、`src/config.zig` L234–306、`bpf/` 目录实测。
- DPDK：`dpdk/init.zig` L16–76、`dpdk/main.zig` L1–40、`dpdk/c.zig` L1–35、
  `zlstack/build.zig` L10–13/L135–183、`zlstack/AGENTS.md` L55。
- TAP：`backend/tap.zig` L1–66、L389–398（`ops` 字段清单）；
  `grep -n '/dev/net/tun' zlstack/src/backend/tap.zig` → 无输出；
  `observability/tap_mirror.zig` L84–106。
