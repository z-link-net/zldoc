# 03 跨进程 ABI 契约

> **文档状态：CURRENT（2026-12-30 源码核查；C 探针实测 `ABI_C_PROBE_PASS checks=258`）**
> 契约唯一真相源是 [zlstack-abi/src/](../../zlstack-abi/src)、[include/zstack_abi.h](../../zlstack-abi/include/zstack_abi.h)
> 以及机器可读清单 [contract/zlstack-contract.json](../../zlstack-abi/contract/zlstack-contract.json)。
> 版本、路径、魔数、消息 ID、能力位、错误码与冻结尺寸由
> [tools/contract/generate.py](../../zlstack-abi/tools/contract/generate.py) 生成到
> `src/contract_generated.zig`、`include/zstack_abi_contract.h` 和
> `contract/generated/contract-tables.md`；不要手工双写。
> 本页只列**跨仓视角**必须知道的常量与纪律；逐类型细节以
> [zlstack-abi Wiki](../../zlstack-abi/docs/wiki/Home.md) 为准。

## 1. 契约层导出面

[zlstack-abi/src/lib.zig](../../zlstack-abi/src/lib.zig) 重导出 15 个契约模块（含生成的 `contract` 常量模块共 16 个导出）：

| 模块 | 职责 | 主要消费方 |
|------|------|------------|
| `handle` | u64 句柄编解码 | zlstack / zlcore / SDK |
| `error_mod` | 统一错误码 | 全部 app 侧 |
| `event` | 64 字节事件布局 | SDK / C 应用 |
| `config` | 56 字节运行时配置 | SDK / daemon |
| `metadata` | ABI 版本 + 能力位 + `zl_*` 元数据符号 | C 应用 / SDK |
| `ipc` | UDS 消息类型、`IpcHeader`、`ShmDescriptor` | zlstack / zlcore |
| `shm_pool` | SHM 池布局、环、`layout_hash` | zlstack / zlcore |
| `shm_control` | 跨进程无锁生命周期控制环 | zlstack / zlcore |
| `shard_direct_shm` | Shard-Direct 独立数据面 region 布局（`ZLSD` v1）、lane/提交描述符、唤醒字指针 | zlstack / zlcore |
| `backend_desc` | `PacketDesc` / `PacketFlags` | zlstack 驱动层 |
| `mgmt_proto` | 管理/遥测协议头 | zlstack / zlstack-cli |
| `lease` | 缓冲区租约语义 | SDK / zlcore |
| ~~`udp_ownership`~~ | **已退役（2026-12-21 Step 2）**：无上层消费者；状态机与旧契约消息 18/19 已删除（见 [16](16-known-limitations.md) §2.11）；bit34 现为 `NEG_CAP_WORKER_RX_EFD`，bit35 现为 `NEG_CAP_SHARD_DIRECT`（原“空洞”状态已结束），消息值 18 现为 `shard_direct_attach` | — |
| `net_addr` | 双栈 `SocketAddr` | 全部 |
| `tls_offload` | Inline TLS 卸载契约（daemon 显式返回 NOT_SUPPORTED，见 [16](16-known-limitations.md)） | zlstack / SDK |

外加三个 C ABI 元数据符号：`zl_abi_version`、`zl_capabilities`、`zl_capabilities_set_override`。

## 2. 布局尺寸表（C↔Zig 双向实测）

2026-12-30 在 `zlstack-abi/` 目录实际执行 `zig build test-abi-c`，输出摘要：

```text
sizeof(zlstack_handle_t)  = 8      sizeof(zlstack_event_t) = 64     sizeof(zlstack_config_t) = 56
offset(event, conn_id)    = 8      offset(event, data_len) = 16     offset(event, data) = 24
offset(config, workers)   = 0      offset(config, port)    = 2      offset(config, reserved) = 24
ABI_MISSING_PROVIDER_REJECTED compiler_exit_code=1
ABI_C_PROBE_PASS checks=258 pointer_bits=64
ABI version: 0.1.0   frozen capabilities: 0x0000000000000001 (ZERO_COPY)
```

C 头中的 `typedef char ..._size_check[...]` 断言集（编译期即拒绝漂移）：

| 类型 | 尺寸 | 证据 |
|------|------|------|
| `zstack_ipc_accept_conn_resp_t` | 48 / legacy 16 | [zstack_abi.h](../../zlstack-abi/include/zstack_abi.h)（2026-12-21 v2 peer IPv4+IPv6） |
| `zstack_ipc_accept_batch_resp_t` | 2504 / legacy 584 | 同上（peer_ip4/peer_port/generation/peer_ip6 追加） |
| `zstack_ipc_header_t` | 8 | [zstack_abi.h](../../zlstack-abi/include/zstack_abi.h) L183 |
| `zlstack_shm_desc_t` | 24 | 同上 L244 |
| `zlstack_config_t` | 56 | 同上 L290 |
| `zlstack_ip_addr_t` | 16 / `zlstack_socket_addr_t` 32 | 同上 L321、L332 |
| `zlstack_packet_desc_t` | 8 | 同上 L358 |
| `zlstack_tls_crypto_info_t` | 80 | 同上 L401 |
| `zlstack_app_accept_entry_t` | 128 | 同上 L423 |
| `zlstack_event_t` | 64 | 同上 L165 |
| `ShardDirectAttachReq` / `ShardDirectAttachResp` | 16 / 64 | [ipc.zig](../../zlstack-abi/src/ipc.zig)；尚无 C typedef，由 `abi_layout_probe.c` 独立 C11 视图锁定 |
| `ShardDirectSubmitDesc` / `ShardDirectLaneControl` / `ShardDirectRegionHeader` | 64 / 256 / 128 | [shard_direct_shm.zig](../../zlstack-abi/src/shard_direct_shm.zig)；同上由探针 C11 视图锁定 |

Zig 侧对应的 comptime 断言（改布局直接编译失败）：
[shm_control.zig](../../zlstack-abi/src/shm_control.zig) L26–30 与 L43–46
（`AppAcceptEntry` 必须 128 字节、`AppCloseEntry` 必须 32 字节）、
[config.zig](../../zlstack-abi/src/config.zig) 的 `@sizeOf(Config) == 56` 测试。

> 复现：`cd zlstack-abi && zig build test-abi-c`（需本机 C 编译器）。

## 3. 魔数命名空间（F7 纪律）

| 魔数 | 值 | 介质 | 定义 |
|------|-----|------|------|
| `"ZLST"` | `0x5A4C5354` | App IPC UDS 报文头根魔数 | [ipc.zig](../../zlstack-abi/src/ipc.zig) `IpcHeader.magic` |
| `"ZLSC"` | `0x5A4C5343` | SHM 生命周期控制环 | [shm_control.zig](../../zlstack-abi/src/shm_control.zig) `SHM_MAGIC` |
| `"ZLMG"` | `0x5A4C4D47` | 管理/遥测协议 | [mgmt_proto.zig](../../zlstack-abi/src/mgmt_proto.zig) `MGMT_MAGIC` |
| `"ZLSP"` | `0x5A4C5350` | App SHM 池头 | [shm_pool.zig](../../zlstack-abi/src/shm_pool.zig) |
| `"ZLSD"` | `0x5A4C5344` | Shard-Direct 独立 region 头（layout v1） | [shard_direct_shm.zig](../../zlstack-abi/src/shard_direct_shm.zig) |

两条必须知道的例外/风险：

1. **`"ZLST"` 被跨仓硬编码为字面量**：`zlcore` 侧校验写作 `record.header.magic != 0x5A4C5354`
   （[zlcore/src/backends/zlstack/ipc.zig](../../zlcore/src/backends/zlstack/ipc.zig) L347），
   不是引用 abi 符号。因此 `IpcHeader.magic` **不可单方改值**——ipc.zig L38–42 的注释已把这条写成契约。
2. **`"ZLST"` 同时被复用为 stats.bin 文件头魔数**：
   `STATS_FILE_MAGIC = 0x5A4C5354`（[zlstack/src/observability/mgmt_server.zig](../../zlstack/src/observability/mgmt_server.zig) L1104）。
   这与 F7「不同介质用不同魔数，避免脏数据静默通过校验」的初衷相冲突，属于**已知不一致**，
   登记在 [16-生态级已知限制](16-known-limitations.md) §4。

## 4. 句柄编码（跨进程语义）

[handle.zig](../../zlstack-abi/src/handle.zig)：u64 句柄，`INVALID = 0`。

| 位段 | 含义 |
|------|------|
| bit 0–46 | `(local_id + 1) & INDEX_MASK`（+1 让 0 保留给 INVALID） |
| bit 47 | type tag：`0 = conn`，`1 = listener` |
| bit 48–63 | shard index |

推论：句柄自带 shard 归属，daemon 与 app 都据此路由；跨 shard 迁移句柄等价于重新编码。
zlcore 侧另有一套 `HandleKind`/`HandleCodec`（[zlcore/src/traits/socket.zig](../../zlcore/src/traits/socket.zig) L46–90），
两套编码的差异见 [09](09-zlcore-dual-backend.md) §5。

## 5. 错误码（唯一词表）

[error.zig](../../zlstack-abi/src/error.zig)：`SUCCESS = 0`，`WOULD_BLOCK = -1`、`BAD_FD = -2`、
`NO_MEMORY = -3`、`INVALID = -4`、`NOT_SUPPORTED = -5`、`BACKEND_UNAVAILABLE = -6`、
`CONN_RESET = -7`、`TIMED_OUT = -8`、`CONN_REFUSED = -9`、`ADDR_IN_USE = -10`、
`CLOSED = -11`、`BUFFER_TOO_SMALL = -12`、`DNS_NOT_CONFIGURED = -13`、`UNKNOWN = -99`。

跨仓含义提示（详见各仓 troubleshooting）：`-6` 通常表示 daemon 未就绪或 IPC 路径不通；
`-2 (BAD_FD)` 在 zlwebserver 侧曾与 `processing_workers = 0` 的错误拓扑相关
（[zlstack/zlstack.toml](../../zlstack/zlstack.toml) `[global]` 注释）。

本段只负责「值是什么」；**值怎么从 daemon 传到 App、在哪儿被改写、为什么热路径只剩 `SendFailed`**
不在本页——见 [21 错误码与故障传播](21-error-semantics.md)。两处列表同源于 `error.zig`，改动时只改源头。

## 6. 能力位与协商

| 位 | 名称 | 来源 |
|----|------|------|
| 0 | `ZERO_COPY` | `metadata.Capability` = C 头 `ZL_ABI_CAP_ZERO_COPY`；`FROZEN_CAPABILITIES` 仅此一位 |
| 1 | `AF_XDP` | 同上 |
| 2 | `DPDK` | 同上 |
| 3 | `TLS` | 同上 |
| 4 | `HTTP3_QUIC` | 同上 |
| 8 / 9 / 10 | `TCP_FAST_OPEN` / `TCP_SACK` / `BATCH_SEND` | 同上 |
| 独立位段 | `NEG_CAP_DYNAMIC_RING`（bit 0）、`NEG_CAP_DNS_CONFIG`（bit 32）、`NEG_CAP_UDP_AUTO`（bit 33）、`NEG_CAP_WORKER_RX_EFD`（bit 34，per-worker RX 唤醒 eventfd）、`NEG_CAP_SHARD_DIRECT`（bit 35，Shard-Direct 独立 region）、`NEG_CAP_PEER_PASSTHROUGH_V2`（bit 36）；`MAX_IPC_RECORD_BYTES` 已由 1024 扩为 4096（AcceptBatch v2 2504 字节） | [ipc.zig](../../zlstack-abi/src/ipc.zig) |

协商规则（[ipc.zig](../../zlstack-abi/src/ipc.zig) L9–16 注释）：

- `RegisterAppResp.negotiated_capabilities` 的 bit 0..63 = `metadata.Capability`（与 C 头同序，由 c_layout_oracle 双端验证）；
  daemon 只回自己支持的子集。
- **SHM 控制环动态容量是独立位段**，与语义能力不重叠。
- 旧版 daemon/app 对未知位**必须忽略**（append-only 协商纪律）。
- **`requested_abi_version` 门控**（`RegisterAppReq.requested_abi_version`；`RegisterAppResp` 结构零改动）：
  `3 = ABI_VERSION_REQUEST_PEER_PASSTHROUGH_V2`（`>=3` 启用 v2 对端透传）；
  `4 = ABI_VERSION_REQUEST_WORKER_RX_EFD`（协商 `NEG_CAP_WORKER_RX_EFD`）。请求 v4 且
  `worker_count ∈ [1, MAX_WORKER_RX_EFDS=MAX_SHM_SHARDS=16]` 时，daemon 创建 N 个 per-worker
  RX eventfd 并在 `register_app` 响应 SCM_RIGHTS 中按 `[rx_efd, tx_efd, worker0..workerN-1]`
  追加下发（共 `2+N` fd，`fd_count ∈ {0,2,3..18}` 合法）；任一创建失败则整组回退为共享 `rx_efd`。
  旧 client（v<4）回 2 fd；旧 daemon 收到 v4 仍按 `>=3` 处理并回 2 fd/无该位，client 检测到
  无能力位后回退共享监听；
  `5 = ABI_VERSION_REQUEST_SHARD_DIRECT`（协商 `NEG_CAP_SHARD_DIRECT`，随后发 IPC 18
  `shard_direct_attach` 取得 region memfd；**当前 zlstack 注册强制要求 v5，低于 v5 返回
  `NOT_SUPPORTED`**，旧数据面已移除）。

## 7. 演进纪律（改契约前必读）

1. **append-only**：`extern struct` 只允许追加字段，`reserved` 区留给未来
   （[config.zig](../../zlstack-abi/src/config.zig) 头部注释、[mgmt_proto.zig](../../zlstack-abi/src/mgmt_proto.zig) F9 注释）。
2. **Zig↔Zig 私有协议不进 C 头**：`mgmt_proto` 的 `extern struct` 只约束 zlstackd ↔ zlstack-cli 两侧同版本重编，
   **不纳入** `c_layout_oracle`（该模块自述 F9 契约边界）。
3. **容量必须 2 的幂**：控制环 `RING_MASK = RING_CAPACITY - 1`
   （[shm_control.zig](../../zlstack-abi/src/shm_control.zig) L60–61）。
4. **缓存行隔离**：所有 SPSC 游标 `align(64)`，`AppAcceptEntry` 特意填充到 128 字节跨 2 条缓存行。
5. **池映射几何由 `layout_hash` 管辖**：creator 写入，ABI `ShmPool.validateMappedPool` 对 magic/version/hash/size/ring/control 全部 fail-closed；zlcore 的 IPC 映射已改为调用该验证器（`mapRegisteredPool`），不再走无指纹的旧偏移分支。部署仍应按 [迁移指南](../../zlstack-abi/docs/wiki/09-versioning-migration.md) 同批重建。
   （[shm_pool.zig](../../zlstack-abi/src/shm_pool.zig) L251–252、L759–760）。
6. **版本轴**：`abi_version`（协商，当前注册请求版本 **5**）/ `POOL_LAYOUT_VERSION`（池几何，当前 **7**，动态子环表 + 睡眠槽拆行）/ `shard_direct_layout_version`（独立 region 布局，当前 **1**）/ `MGMT_VERSION`（管理协议）/
   `metadata.version`（semver）多轴独立，任何一轴变化都要同时评估两侧二进制。2026-12 起 accept 环已统一迁入
   `AppControlShm`，不再有独立的旧版接受环（[shm_control.zig](../../zlstack-abi/src/shm_control.zig)、
   [shm_pool_types.zig](../../zlstack-abi/src/shm_pool_types.zig)、
   [shard_direct_shm.zig](../../zlstack-abi/src/shard_direct_shm.zig)）。

## 8. 消费方接入方式

| 消费方 | 方式 | 证据 |
|--------|------|------|
| zlstack / zlcore / zlstack-sdk / zlstack-cli | Zig 模块 `@import("zlstack_abi")` | 各仓 `build.zig.zon` + `build.zig` 的 `addImport` |
| C / C++ 应用 | 链接 `zlstack_abi` 静态库 + `include/zstack_abi.h`（含生成的 `zstack_abi_contract.h`；**42** 个 `zstack_*` 原型 + **3** 个 `zl_*` 元数据入口²） | [zlstack-abi/include/zstack_abi.h](../../zlstack-abi/include/zstack_abi.h) |
| Go / Rust / Python / Node.js | 经 `zlstack-sdk` 的 FFI 绑定 | [zlstack-sdk/bindings/](../../zlstack-sdk/bindings) |

² 符号数复现（按行首返回类型声明的原型）：`grep -nE '^[a-zA-Z_].*zstack_[a-z0-9_]+\(' zlstack-abi/include/zstack_abi.h | wc -l` → `42`；
`grep -nE '^[a-zA-Z_].*zl_[a-z0-9_]+\(' include/zstack_abi.h | wc -l` → `3`。

> 缺 provider 符号时的行为是**编译期拒绝**（实测 `ABI_MISSING_PROVIDER_REJECTED compiler_exit_code=1`），
> 而不是运行时崩溃。排查见 [zlstack-abi Wiki 14-troubleshooting](../../zlstack-abi/docs/wiki/14-troubleshooting.md) §2。

## 相关页面

- 控制面消息与路径：[04-控制面：UDS 与管理协议](04-control-plane-ipc.md)
- SHM 环与描述符：[05-数据面：共享内存环与零拷贝](05-shared-memory-dataplane.md)
- 布局防漂移门禁：[13-构建系统与测试门禁](13-build-test-gates.md) §4
- 错误码的跨进程传播与三套词表：[21-错误码与故障传播](21-error-semantics.md)

## 编写依据

- 实测：`cd zlstack-abi && zig build test-abi-c`（2026-12-30，输出见 §2）。
- 常量与断言：`zlstack-abi/src/*.zig`、`include/zstack_abi.h` 逐行读取。
- 消费方接入：各仓 `build.zig` / `build.zig.zon` 与 `zlstack-sdk/bindings` 目录实测。
