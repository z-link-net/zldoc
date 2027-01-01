# 07b AF_XDP 与 DPDK 后端对比与选型

> **文档状态：CURRENT（2026-10-31 源码核查 + 双机实测数据溯源）**
> 本页回答一个问题：**这台机器该跑 AF_XDP 还是 DPDK**。
> 结论先给出：**当前生态的主路径是 AF_XDP**；DPDK 是**已跑通原生 PMD、但能力面 narrower 的第二后端**。
> 后端机制细节见 [07-驱动后端](07-backend-drivers.md)，实测方法与全量数据见 [14-性能基准](14-performance-baseline.md)。

## 1. 规模与投入度的客观差距

`zlstack/src/backend/` 实测（`wc -l`，2026-10-31）：

| 后端 | 文件 | 行数 | 说明 |
|------|------|------|------|
| **af_xdp/** | 27 个 `.zig` | **7,142** | 含 `rx_path/tx_path/ring_init/real_mode_helpers/umem/free_ring_manager/queue_manager/port_registry/numa_manager/xsk_poll_driver/bpf/sim` 等 |
| **dpdk/** | 15 个 `.zig` + `dummy.c` + `dpdk_import.h` | **2,250** | 结构更扁：`init/queue/rx/tx/mempool/packet_bridge/numa/c` |
| tap.zig | 1 | 398 | 内存环模拟（[07](07-backend-drivers.md) §5） |
| trait / select / engine | 3 | 661 | vtable + 硬件矩阵 + 编译期引擎脚手架 |

配置面同样不对称：`src/config.zig` 中 `af_xdp_` 前缀出现 **93** 次、`dpdk_` 前缀 **20** 次（`grep -c`）。
这不是审美问题，而是**可调参数的数量级差异**——DPDK 侧能拧的旋钮远少于 AF_XDP 侧。

`BackendOps`（[trait.zig](../../zlstack/src/backend/trait.zig) L40–69）共 13 个槽位（6 必填 + 7 可选）。实际填法：

| 槽位 | af_xdp | dpdk | tap |
|------|:------:|:----:|:---:|
| `init/deinit/send/recv/sendBatch/recvBatch/poll/stats`（必填 6+2） | ✅ | ✅ | ✅ |
| `recvBatchPkt` / `sendBatchPkt`（零拷贝指针路径） | ✅ | ✅ | ❌ null |
| `selectQueue`（调用线程选队列上下文） | ✅ | ✅ | — |
| **`flushTxKick`**（主动踢 TX） | ✅ | ❌ null | ❌ |
| **`processCompletions`**（busy-poll 中回收 TX completion） | ✅ | ❌ null | ❌ |

`processCompletions` 的注释写明了它为什么存在：
「用于在 busy-poll 循环中定期调用，**防止 TX completion 堆积导致系统挂死**」（trait.zig L59–61）。
DPDK 不填它，是因为 `rte_eth_tx_burst` 的完成回收由 PMD 内部描述符环管理，不需要外置踢环——这是**语义差异而非缺失**。

## 2. 机制层对比（决定运维形态的一切差异）

| 维度 | AF_XDP | DPDK |
|------|--------|------|
| 网卡归属 | **仍在内核**：驱动模式下挂 XDP 程序，`xdp_ports` / `xsks_map` 两个 pinned map 做端口→socket 重定向 | **脱离内核**（原生 PMD）：网卡绑到 `vfio-pci`，内核 `ixgbe` 不再看到该口；vdev 模式则仍借内核 socket |
| 内核版本 | README L81：**Linux 5.4+**；代码里另有两处更严的分界——`ring_init.zig` L13/L29「必须在 `XDP_UMEM_REG` 之前/之后调用（内核 **5.11+** 要求）」、`main.zig` L520「configure UMEM ring sizes AFTER `XDP_UMEM_REG`（kernel **6.14+**）」，L1434 还记录 6.14 的 `xsk_poll()` 在 `NEED_WAKEUP` 未设置时的行为差异 | 无内核版本门槛，但有 **IOMMU/vfio** 门槛 |
| 内存模型 | **UMEM**（memfd + 大页，`MFD_HUGE_*`）+ `XDP_UMEM_REG`；chunk 4096、headroom 256（[05](05-shared-memory-dataplane.md)） | **rte_mempool**（`rte_pktmbuf_pool_create`，默认 `dpdk_mempool_size = 8192`）+ EAL 大页 |
| 零拷贝 | 两档：网卡侧 `XDP_ZEROCOPY`（`zc_policy = require/prefer/allow_copy` 三档，fail-closed 见 §4）；App 侧 **UMEM chunk 借出**（`FLAG_LENT` / `sendLent` / Lend Arbiter） | 只有网卡侧 DMA 直达 mbuf 的收益；**没有 UMEM 借出通道**（§3） |
| RSS 分流 | 启动脚本用 `ethtool -X hkey` 写硬件 Toeplitz key，`ethtool -L combined` 对齐队列数；BPF 侧另有 `af_xdp_software_rss` 开关（`main.zig` L248–251 写入 XDP config） | 硬件 RSS + `rte_flow`；`dummy.c` 内置 40 字节 Toeplitz key，注释明确「**与 AF_XDP 软件 RSS 使用的标准 Toeplitz 键一致**」——两个后端的分流结果可互相校验 |
| 睡眠/唤醒 | `XDP_NEED_WAKEUP` + `app_sleeping_count` 闭环（默认 `af_xdp_use_need_wakeup = false`） | busy-poll 为主，`poll()` 语义由 PMD 承担 |
| 抓包可见性 | 旁路后可用镜像 TAP（`observability/tap_mirror.zig`，`zlstack-cli mirror` 开关） | 原生 PMD 下**内核侧完全没有该口**，tcpdump 不可用；vdev(`net_af_packet`) 模式反而可见 |
| 构建 | `zig build -Dbackend=af_xdp`，纯 Zig + libc，无外部库 | `zig build -Dbackend=dpdk` 才 `linkSystemLibrary("dpdk")`（[build.zig](../../zlstack/build.zig) L10、L135–136、L160、L183）——**默认构建根本不依赖 DPDK** |
| 专属可执行程序 | — | `dpdk_connectivity_check`（[src/dpdk_connectivity_check.zig](../../zlstack/src/dpdk_connectivity_check.zig)：EAL→链路状态/MAC→**构造 ARP 广播探测**→收包解析 Ether/ARP/IP→TX/RX 计数判定连通性；未开 DPDK 选项时打印提示并直接返回） |

## 3. 最关键的一条能力差异：DPDK 上没有 UMEM 借出

这不是推测，而是**一次真实故障的修复记录**（docs/dual-host-benchmark.md（`zlstack/docs/dual-host-benchmark.md` 当前工作树缺失） §23 根因 2，2026-10-28）：

```text
DPDK 模式误触 UMEM Lend 零拷贝通道导致 error.BadFd：
  register.zig:configureAppLendRing 盲目初始化 UMEM 借出栈，DPDK 模式下无 UMEM，
  导致 App 取得 chunk 并以 FLAG_LENT 发送后，在 tx_drain.zig 的 sendLentLocked 处
  因 handle 与 UMEM 不匹配报错 error.BadFd 丢弃。
修复：在 configureAppLendRing 与 tx_drain.zig 中加入 backend == .af_xdp 守卫（配置经 `config_access`/`cfg_injection` 注入读取），
     DPDK 模式下禁用 UMEM Lend，一律走标准 SHM TX ring。
```

**2026-12-31 现状校正**：`tx_drain.zig` 已随 Shard-Direct 唯一数据面改造删除；借出几何发布现位于
`ipc/uds/bind.zig::publishLendGeometry`（读取 AF_XDP 借出池几何，非 AF_XDP 后端几何为 0、
`lend_geometry_published` 保持 false，`share_umem` 返回禁用/零几何），lent 提交由
`runtime/app/shard_direct_consume.zig::sendLentSlice` 消费。注册阶段 `configureAppLendRing`
仅清零占位，等待后端就绪后发布。

历史守卫（2026-10 故障修复，作为回归背景保留）：

| 位置 | 行为 |
|------|------|
| 历史 `ipc/uds/register.zig` `configureAppLendRing` | `if (global.backend != .af_xdp)` → 借出栈四字段**清零并 return**（不 `lendInitStack()`）；现逻辑演化为占位清零 + `bind.zig` 按 AF_XDP 数据面就绪发布几何 |
| 历史 `ipc/uds/tx_drain.zig` | 非 af_xdp 不进入 `sendLentLocked` 的 UMEM 路径（该模块已删除） |

**对应用的直接含义**：`zstack_alloc_tx_buf` / `zstack_send_commit`（[11](11-sdk-and-cli-toolchain.md) §2）与 zlcore 的 `sendLent()` 在 DPDK 后端上**没有收益路径**，
`sendLent` 会逐级回退到普通 `send()`（Shard-Direct `pushCopy` 路径，[06](06-end-to-end-flows.md) §5），即「**多一次 memcpy**」。
零拷贝借出相关的调参项（`af_xdp_lend_chunks`、`lend_high_watermark/lend_low_watermark`）在非 af_xdp 后端上是**死配置**。

## 4. 两者的失败姿态：一个拒降级，一个拒启动

| | AF_XDP | DPDK |
|---|--------|------|
| 零拷贝降级 | `zc_policy` 三档：`require` 时 bind 失败**直接报错拒绝回落**（`real_mode_helpers.zig` L92–94 原文「Refusing fallback to XDP_COPY (fail-closed)」）；`prefer`/`allow_copy` 才重试 `XDP_COPY` 并打 warn（L104–105） | 无对应概念（PMD 本身就是 DMA 到 mbuf） |
| 后端 init 失败 | **exit(1)**，不自动回退到别的后端（`main.zig` bootInitBackend fail-closed，[07](07-backend-drivers.md) §1） | 同左 |
| 原生 PMD 踩坑史 | — | §23 记录了三轮闭环：① SYN Cookie 的 Window Scale 不匹配导致「21 字节窗口锁死」；② UMEM Lend 误触（§3）；③ `bindWorkerToQueue` / `registerWorker` 原仅支持 AF_XDP，DPDK 下报 `BackendUnavailable` 且未设 CPU 亲和度——现已在 `zig_api.zig` 增加 DPDK 分支（`sched_setaffinity` + `dpdk.ops.selectQueue`）并修正 `io_plane.zig` 传参 |

坑 ① 值得单独注意：它不在 DPDK 代码里，而在 `zlink` 的 `tcp_syn_cookie_handler.zig`（SYN-ACK 通告了带 Window Scale 的选项但无状态校验把 `snd_wscale` 置 0）。
**换后端会把协议引擎的隐藏缺陷暴露出来**——这是「后端差异」中风险最高的一类。

## 5. 部署前置对比（照抄即可用）

`scripts/ops/start_dpdk.sh` 与 `scripts/ops/start_af_xdp.sh` 的实际动作差异，比任何形容词都清楚：

| 步骤 | DPDK（`--pmd`，默认；`--vdev` 可选） | AF_XDP |
|------|--------------------------------------|--------|
| 网卡归属 | `modprobe vfio-pci` → `echo 1 > /sys/module/vfio/parameters/enable_unsafe_noiommu_mode` → `ip link set dev $IFACE xdp off` → `ip link set dev $IFACE down` → `dpdk-devbind.py --bind=vfio-pci $PCI_ADDR`，端口名 = PCI 地址（`DPDK_PCI_ADDR` 默认 `0000:00:10.1`） | **设备留在内核**：`ethtool -A ... rx off tx off`（关流控）、`ethtool -L combined $q_count`、`ethtool -G rx 8192 tx 8192`、`ethtool -X hkey $RSS_KEY` 并回读校验 |
| 大页 | `echo 4096 > .../hugepages-2048kB/nr_hugepages` | `echo 768`（注释：UMEM + SHM 池约 1.5GB） |
| 内核网络栈调优 | 不需要（口已归 vfio） | 仍下发一批 `sysctl`：`net.core.netdev_max_backlog=65536`、`rmem_max/wmem_max=64MB`、`netdev_budget=1200`、`tcp_rmem/tcp_wmem`，并 `net.ipv6.conf.$IFACE.disable_ipv6=1` |
| 清理 | `stop` 时 `rm -f /dev/hugepages/zlstack_shm_pool_*`，并检测若网卡在 `vfio-pci` 则 **`dpdk-devbind.py --bind=ixgbe` 恢复内核驱动** + `ip link set up`（脚本 L48–53） | 同样清 `/dev/hugepages/zlstack_shm_pool_*`，并把 `nr_hugepages` 复位为 0（L425–439） |
| 自检 | `dpdk_connectivity_check` | `bpftool net list`（脚本 L277/L465 用于确认 XDP 挂载与卸载干净） |
| 回归入口 | `scripts/gate/regression_test_dpdk.sh`（完整/`--no-build`/`--test-only`/`--stress`，**独立退出码**：0 全通过、1 构建失败、2 启动失败、3 连通性失败、4 压测未达标）；`scripts/gate/check_dpdk_compile.sh` | `start_af_xdp.sh` / `start_af_xdp_multi.sh` + 回归矩阵（[13](13-build-test-gates.md)） |

> `enable_unsafe_noiommu_mode=1` 是 DPDK 原生 PMD 的**明确安全让步**：无 IOMMU 隔离时任意 DPDK 进程可 DMA 到任意物理内存。
> 生产环境要么开 IOMMU/VT-d 并走 vfio 带隔离模式，要么用 AF_XDP。详见 [18-安全边界](17-security-boundaries.md)。

## 6. 实测数据：DPDK 不是"更快的那个"

以下数字**直接摘自** `zlstack/docs/dual-host-benchmark.md`（双机拓扑：SUT `192.168.2.148` Intel X540-AT2，GEN1 `.31` / GEN2 `.32`；Append-Only 规范，严禁覆盖历史轮次）。

### 6.1 §20（2026-10-20）：DPDK 走 `af_packet` vdev 时

| 场景 | DPDK（`packet_io="dpdk"`，`--no-pci --vdev=net_af_packet0`） | AF_XDP Round 3（端口分离 + Worker 亲和修复后） |
|------|---|---|
| HTTP/1.1 明文 单端口 | 31,936.90 QPS | 23,459.50 QPS |
| HTTP/1.1 明文 4 端口聚合 | 18,910.30 | **20,981.90**（AF_XDP 反超） |
| HTTP/1.1 + TLS 单端口 | 26,032.90 | 10,267.40 |
| HTTP/2 h2c 单端口 | 185,674.00 | 139,642.70 |
| HTTP/2 h2c 4 端口聚合 | 173,169.70 | **191,845.00** 🚀（AF_XDP 反超） |
| HTTP/2 + TLS 单端口 | 160,645.00 | 79,922.00 |
| HTTP/3 QUIC 单端口 | 30,804.20 | 23,997.30（GEN1）/ 35,855.00（GEN2） |

**读法警告**：这一轮的 "DPDK" 是 `net_af_packet` 虚拟设备（**每个包仍过内核 socket**），
它在纯小包/短连接场景占优更多来自 vhost 侧调度与当时 AF_XDP 尚未做的端口分离/亲和修复，
**不能当作「DPDK 原生优于 AF_XDP」的证据**。同一张表里 AF_XDP 已在两个多端口聚合场景反超。

### 6.2 §23（2026-10-28）：DPDK 切到原生 PMD（`net_ixgbe` + `vfio-pci`，4 IO Worker 绑 CPU 1–4，4 App 绑 CPU 8–15，ReleaseFast）

| 场景 | 聚合 QPS | P50 | P99 | 错误 |
|------|----------|-----|-----|------|
| HTTP/1.1 明文 单端口 600 并发 | 60,845.45 | 7.3ms | 101.2ms | 0 |
| HTTP/1.1 明文 阶梯 6,000 并发 | 43,172.24 | 97.3ms | 4,490ms | 0 |
| HTTP/1.1 明文 4 端口均衡 4,800 并发 | 48,842.84 | 18.5ms | 1,120ms | 0 |
| HTTP/1.1 + TLS 600 并发 | 40,099.35（相对明文 -34.1%） | 10.2ms | 466.0ms | 0 |
| **HTTP/2 + TLS** 120 连接 / 1,200 在途流 | **304,238.00** 🚀 | 3.8ms(mean) | 12.4ms | 0 |
| **HTTP/2 + TLS** 300 连接 / 6,000 在途流 | **483,946.20** 🚀 | 9.8ms(mean) | 28.6ms | 0 |
| HTTP/3 QUIC 12 连接 / 180 在途流 | 30,489.80 | 4.2ms | 20.4ms | 0 |
| HTTP/3 QUIC 120 连接 / 2,400 在途流 | **51,583.40** 🚀 | 34.4ms | 225.6ms | 0 |

原生 PMD 的 H2 多流上限（≈48.4 万 QPS）**显著高于** §6.1 的 vdev 与 AF_XDP 数据，
但这组数与 §6.1 **不可直接相减**（并发模型/在途流数/端口数都不同）。可比的部分是：
**HTTP/1.1 短连接上 DPDK PMD（60.8k）与 vdev（31.9k）的量级差**，说明 vdev 模式下内核 socket 确实是瓶颈。
每档 **0 错误 / 0% 错误率**，是这轮"能不能用"的核心结论。

### 6.3 复现命令（摘自 §23 四）

```bash
./scripts/bench/http/run_stepped_bench.sh 8080 10 "1200,3000,6000" 3 http 2      # H1 阶梯
./scripts/bench/h2h3/run_6ip_h2_bench.sh 8443 10 50 20 https                      # H2+TLS 300 conn / 6000 streams
./scripts/bench/h2h3/run_6ip_h3_bench.sh 10 20 20                                 # H3 120 conn / 2400 streams
USE_ZLBENCH=0 ./scripts/bench/http/run_6ip_multi_bench.sh 8443 10 100 2 https     # H1+TLS
```

## 7. 选型决策表

| 你的处境 | 选择 | 理由 |
|----------|------|------|
| 云主机 / 无独占网卡 / 需要保留内核可见性（tcpdump、既有监控） | **AF_XDP** | 设备留在内核，`ethtool`/`bpftool` 直接可用；`mirror` TAP 可抓旁路流量 |
| 物理机 + 10/25GbE + 有 IOMMU，追求 H2/H3 多流极限吞吐 | **DPDK 原生 PMD** | §6.2 的 30–48 万 QPS 量级；PMD busy-poll 无 doorbell 往返 |
| 需要 UMEM 借出端到端零拷贝（`sendLent` / `zstack_send_commit` 有收益） | **AF_XDP（唯一）** | §3：非 af_xdp 后端借出栈被清零，`sendLent` 恒回退 |
| 内核 < 5.11，或大页不可用 | **AF_XDP 拷贝模式**（`zc_policy = allow_copy`）或 **DPDK vdev** | `ring_init` 的 5.11+ 顺序要求；`/dev/hugepages` 缺失时池会回落 `/dev/shm`（[05](05-shared-memory-dataplane.md) §1） |
| 想在同一份代码上验证驱动差异 / 写新后端 | 按现有 `BackendOps` vtable 实现新后端 | `NicQueueEngine(DriverImpl)` 已于 2026-12-21 退役（无生产消费者，见 [16](16-known-limitations.md) §2.2） |
| 笔记本 / 无 root / CI | **tap**（内存环模拟）或 `-Dbackend=posix` 走 zlcore POSIX 门面 | [09](09-zlcore-dual-backend.md) §6 |

## 8. 需要如实登记的现状

| # | 事实 | 证据 |
|---|------|------|
| 1 | `-Dbackend` 的**默认值是 `tap`**（`b.option(...) orelse (b.option("driver",...) orelse "tap")`），不是 af_xdp | [build.zig](../../zlstack/build.zig) L30–31 |
| 2 | DPDK 默认也是 **`af_packet` vdev**（`dpdk_use_vdev = true`、`dpdk_vdev_type = "af_packet"`），原生 PMD 需显式改配置/脚本 `--pmd` | `config.zig` L234–306 区间；`start_dpdk.sh` L27–31 |
| 3 | **DPDK 无 UMEM 借出通道**，`sendLent`/`zstack_alloc_tx_buf` 在其上无收益路径 | §3 两处守卫 |
| 4 | DPDK 不填 `flushTxKick` / `processCompletions`（语义差异，但意味着自适应 kick 那条优化在 DPDK 上不适用） | `dpdk/main.zig` L383–395 vs `af_xdp/main.zig` L1724–1738 |
| 5 | DPDK 可调参数只有 20 项 vs AF_XDP 93 项 | `grep -c` on `config.zig` |
| 6 | 原生 PMD 曾踩的坑 ① 根因在 **zlink**（SYN Cookie wscale），不在后端代码 | §4 引用 §23 记录 |
| 7 | DPDK 原生 PMD 需要 `enable_unsafe_noiommu_mode=1`（在无 IOMMU 环境下），安全边界让渡 | `start_dpdk.sh` L80 |
| 8 | `tier3_af_xdp_generic` 档位**没有对应驱动映射**；`HARDWARE_MATRIX` 14 条以 ixgbe/i40e/mlx5 等为主 | `backend/select.zig` L21–120（[07](07-backend-drivers.md) §4） |
| 9 | §20 的 "DPDK 基准" 是 **vdev 模式**，与 §23 的 **原生 PMD** 不可同表混读（本文已分列） | `dual-host-benchmark.md` L702 vs L1288 |

## 相关页面

- [07-驱动后端：AF_XDP / DPDK / TAP](07-backend-drivers.md)（每个后端的内部机制与参数默认值）
- [05-数据面：共享内存环与零拷贝](05-shared-memory-dataplane.md)（UMEM 借出为何只在 af_xdp 成立）
- [14-性能基准与容量画像](14-performance-baseline.md)（本页数据的完整轮次、方法学与判读口径）
- [15-运维与脚本入口](15-operations-runbook.md)（`start_*` / `regression_test_*` 全家福）
- [18-安全边界与信任模型](17-security-boundaries.md)（vfio noiommu、内核侧隔离面差异）
- [16-生态级已知限制](16-known-limitations.md) §2（P2 统一驱动现状）

## 编写依据

- 规模与 vtable：`wc -l zlstack/src/backend/*`（2026-10-31）；`backend/trait.zig` L40–69；`dpdk/main.zig` L383–395；`af_xdp/main.zig` L1724–1738。
- 内核门槛：`zlstack/README.md` L81；`backend/af_xdp/ring_init.zig` L13/L29；`main.zig` L520/L1434。
- 零拷贝三档与 fail-closed：`af_xdp/real_mode_helpers.zig` L92–125；`config.zig` L234–306（`af_xdp_zc_policy = .prefer`）。
- UMEM 借出守卫：`ipc/uds/register.zig` L66–84；故障与修复记录 `docs/dual-host-benchmark.md` §23 根因 1/2/3（L1288–1297）。
- RSS 一致性：`dpdk/dummy.c` 头部 `zl_default_rss_key` 注释；`dpdk/queue.zig` L54–55；`scripts/ops/start_af_xdp.sh` L129–140；`af_xdp/main.zig` L248–251。
- 部署前置：`scripts/ops/start_dpdk.sh` L2–95、`scripts/ops/start_af_xdp.sh` L101–183/L277/L425–439、`scripts/gate/regression_test_dpdk.sh` L1–20（退出码 0/1/2/3/4）。
- 构建门：`zlstack/build.zig` L10–13、L30–31、L135–136、L160–190（`dpdk_connectivity_check` 产物）；`src/dpdk_connectivity_check.zig` L1–30。
- 实测数据：`zlstack/docs/dual-host-benchmark.md` §20（L685–761，含测试模式定义 L702–703）与 §23（L1284–1360，含复现命令）。
