# 09 zlcore 双后端门面契约

> **文档状态：CURRENT（2026-12-31 源码核查；含 Shard-Direct TX 与 peer passthrough v2 IPv4+IPv6）**
> zlcore 是**唯一面向应用的门面**：同一套 API 在编译期分流到 POSIX 内核栈或 zlstack 用户态栈。
> 本页写「契约如何被强制」与「两个后端的真实差异」，契约门禁参见
> [zlcore/scripts/ci_gate.sh](../../zlcore/scripts/ci_gate.sh)。

规模参照（`find zlcore/src -name '*.zig' | wc -l` → **72** 个文件）：

| 目录 | 文件 | 行数 | 角色 |
|------|------|------|------|
| `src/traits` | 12 | 1,510 | 抽象接口 + comptime 契约检查器 |
| `src/impl` | 25 | 9,266 | 默认实现（posix / tls / quic / default / kernel） |
| `src/backends` | 20 | 7,684 | zlstack 后端（UDS + SHM + SPSC） |
| `src/protocols` | 1 | 123 | UDP 协议抽象 |
| `src/utils` | 12 | 1,430 | 亲和性、安全随机、`swallowed` 等 |

## 1. 编译期分流点

[lib.zig](../../zlcore/src/lib.zig) L44–50：

```zig
pub const impl = struct {
    pub const socket = if (build_options.enable_zlstack)
        @import("backends/zlstack/socket.zig")
    else
        @import("impl/posix/socket.zig");
```

- 分流发生在 **comptime 的 import 选择**，不是运行期分支，也不是虚表：
  上层 `zlcore.impl.socket.*` 直接绑定到具体 struct 的函数，可被内联。
  这正是 P0 目标「坚决弃用动态虚表，采用 `comptime` 泛型单态化」的落点。
- 构建选项 `-Dbackend=posix|zlstack`（[build.zig](../../zlcore/build.zig) L7，默认 **posix**）
  只驱动 `build_options.enable_zlstack` 这一个布尔（L37、L97 注释）。

同一文件的另外三个门控：

| 选项 | 效果 |
|------|------|
| `-Denable_deprecated_direct` | 把 `impl.direct_socket` / `backends.zlstack_direct` / `impl.kernel_event_loop` / `kernel_buffer_pool` 重新编入编译图（默认导出 `struct {}` 空占位） |
| `-Denable_tls_test_stub` | TLS 测试替身；**测试步骤强制为 `true`**（build.zig L67），与生产构建解耦 |
| `test_options.enable_zlstack` | 与生产同值（L65），保证双后端各自跑自己的测试 |

> 废弃原因写在源码注释里：direct in-process 适配层「accept 恒 `WouldBlock`、UDP 全 stub，
> 且从未被真实执行路径使用」，因此**不再导出**以「避免误用面」（lib.zig L29–33、backends/zlstack/socket.zig L27–30）。
> 这 15 处 `extern fn zl_*` 只存在于该废弃文件中，不构成 zlcore 对 zlstack 的运行期依赖（[01](01-ecosystem-map.md) §2）。

`SocketTransport = { daemon_ipc, embedded_direct }` 枚举仅为兼容历史调用方保留，
注释明确「生产路径固定为 `daemon_ipc`（UDS 控制面 + HugePage SHM 数据面）」（lib.zig L96–103）。

## 2. 契约由 comptime 检查器强制（不是文档约定）

[traits/socket.zig](../../zlcore/src/traits/socket.zig) L205–231 `isSocketApi(comptime T: type) bool`
断言 **23 项方法签名**：

| 组 | 方法 |
|----|------|
| 生命周期 | `initRuntime()`、`registerWorker(WorkerConfig) !u32`、`unregisterWorker(u32)`、`getWorkersCount(alloc) usize`、`getQueueCount(alloc) usize` |
| TCP | `listen(u16) !u64`、`accept(u64) !u64`、`connect([]const u8,u16) !u64`、`send(u64,[]const u8) !usize`、`recv(u64,[]u8) !usize`、`close(u64) !void`、`sendBatchMulti([]const SendRequest) !usize` |
| 事件循环 | `waitOn(u16,i32) !usize`、`driveOnce() !usize`、`driveAndPublish() !usize`、`reapOn(u16) ?SocketEvent` |
| UDP | `udpOpen(u16) !UdpHandle`、`udpClose(UdpHandle) !void`、`udpSendTo(UdpHandle,u32,u16,[]const u8) !usize`、`udpRecv(UdpHandle,[]u8)`、`recvZc(UdpHandle)`、`recvUdpZc(UdpHandle) !UdpDatagramView`、`releaseZcBuffer(*anyopaque)` |

两个后端各自在文件末尾自证（违反即**编译失败**）：

```zig
// impl/posix/socket.zig L1087–1088
if (!socket_traits.isSocketApi(@This())) @compileError("impl/posix/socket.zig violates isSocketApi contract");
// backends/zlstack/socket.zig L127–128   同样的断言
```

配套还有 `isEventLoopApi`（[traits/event_loop.zig](../../zlcore/src/traits/event_loop.zig) L52）与
**契约反向自测**：traits/socket.zig L234 起定义 `ContractProbe`（故意让签名漂移的假实现），
断言 `isSocketApi` 必须拒绝它——防止检查器本身退化成「恒真」。

签名辅助器 `hasFn` / `hasFallibleFn` / `hasVoidOrFallibleVoid` / `hasFallibleAny` 按参数元数 + 返回类型匹配；
`udpRecv` / `recvZc` 用 `hasFallibleAny` 放宽返回类型，注释说明理由：
「`UdpRecv` / `ZcBuffer` 由各后端定义具体结构（posix 与 zlstack 字段不同），
只强制要求『可失败 + 参数签名正确』，**避免为了对齐契约而复制类型**」。
这是一处有意的契约松耦合，不是漏检。

## 3. zlstack 后端的组织方式

[backends/zlstack/socket.zig](../../zlcore/src/backends/zlstack/socket.zig) 只有 **130 行**：
它不写实现，而是把 20 个子模块 re-export 成契约面：

```text
ffi / runtime / conn / worker_epoll / pending_rx / event_queue / close_queue
ipc_client / transfer / poll / udp / shm / stats
  ↓ pub const listen = ipc_client.listen;  等 12 条直连绑定
```

真正的实现落位（[10-zlwebserver 与 zlquic 集成](10-applications.md) 会看到调用侧视角）：

| 模块 | 行数级别 | 职责 |
|------|----------|------|
| `ipc_client.zig` | ~1340 | 注册/绑定/accept/句柄缓存/池 mmap（[06](06-end-to-end-flows.md) §2–4） |
| `transfer.zig` | ~420 | `send` / `sendLent` / `recv` / `recvZcTcp` / `close` / `sendBatchMulti`（§6） |
| `conn.zig` / `event_queue.zig` / `close_queue.zig` | — | 连接表、per-worker 事件队列、批量 close |
| `shm.zig` | ~1130 | 池头/环指针、睡眠计数、UMEM 借出直写侧 |
| `worker_epoll.zig` / `poll.zig` | — | per-worker epoll 与 `waitOn` 循环 |
| `udp.zig` / `pending_rx.zig` / `stats.zig` / `ffi.zig` | — | UDP、RX 积压、阶段统计、C ABI 出口 |

## 4. 与 zlstack-abi / zlquic 的关系

| 关系 | 事实与证据 |
|------|------------|
| zlcore → zlstack-abi | **唯一直接 ABI 依赖**。上层应用（如 zlwebserver）通过 zlcore **间接**访问 zlstack-abi，避免直接依赖；zlquic 本身不依赖 zlstack-abi |
| zlcore → zlstack | **无构建依赖**（`build.zig.zon` 只有 `zlstack_abi` 与 `zlquic`）。这就是「换后端不改应用」的实现基础 |
| zlcore → zlquic | zlcore **实现并注入** zlquic 定义的 `CryptoProvider` vtable：[impl/quic/quic_crypto.zig](../../zlcore/src/impl/quic/quic_crypto.zig) 头部自述「QUIC 加密的唯一实现位置；zlquic 通过此 provider 获取加密能力，不直接接触任何加密库」。依赖方向被写成注释：`zlcore ──引用──▶ zlquic（定义接口）` |
| zlcore → zlink | **禁止**。`scripts/gate/ci_gate.sh` Step 2/5 静态审计（[02](02-architecture-and-dependencies.md) §3.3） |

`quic_crypto.zig` 的算法栈：AES-128-GCM（AEAD）+ HKDF-SHA256 + AES-ECB（HP 头保护），
全部来自 Zig 标准库经 `traits.crypto` 抽象；HKDF-SHA384 由 `HmacSha384` 手工构造
（注释：Zig 0.16 提供 `HkdfSha256/512` 别名但**缺 `HkdfSha384`**）。

另注：`lib.zig` L8–11 设置 `std_options.log_level = .err`，
理由写得很直白——zlcore 作为共享库编译时若不抑制，`socket.send` 等热路径每次调用都打日志，「严重影响 QPS」。

## 5. 句柄编码：两套并存

| 套 | 定义 | 布局 | 使用面 |
|----|------|------|--------|
| ABI 句柄 | [zlstack-abi/src/handle.zig](../../zlstack-abi/src/handle.zig) | bit 0–46 `(local_id+1)`、bit 47 type tag（0 conn / 1 listener）、bit 48–63 shard | 跨进程通信、daemon 路由 |
| 门面句柄 | [traits/socket.zig](../../zlcore/src/traits/socket.zig) L52–84 `HandleKind`/`HandleCodec` | bit 56–63 `kind`（`invalid=0` / `posix_fd=1` / `zlstack_conn=2`）、bit 0–55 payload | zlcore 内部区分两种后端的句柄 |

`decodePosixFd` 还带**向后兼容**分支：未打 tag 的裸 fd（`0 < h ≤ maxInt(i32)`）直接当 fd 返回。
两套编码的换算发生在 zlstack 后端内部；应用侧只看到 `u64`。
[03](03-abi-contract.md) §4 讲的是 ABI 那一套。

## 6. 两个后端的真实差异（选型前必读）

| 维度 | posix | zlstack |
|------|-------|---------|
| 是否需要 daemon | 否 | **是**（`/var/run/zlstack.sock` 必须可达，否则 `-6 BACKEND_UNAVAILABLE`） |
| 句柄语义 | tagged fd | tagged `conn_id`（自带 shard 位段） |
| `peerAddr()` | 返回真实 IPv4/IPv6 | **IPv4+IPv6 已透传（2026-12-21）**：daemon 协商 `NEG_CAP_PEER_PASSTHROUGH_V2` 后缓存 `PeerAddr`（family/ip4/ip6/port + generation）；仅未协商该能力的旧 daemon 返回 `null` |
| 零拷贝 | 无 | `sendLent` / `recvZcTcp` / UMEM 借出（[05](05-shared-memory-dataplane.md) §6–7） |
| 批量 API | 有实现但语义较薄 | `acceptBatch` 三层回退、`sendBatchMulti`、批量 close |
| 抓包可见性 | 标准工具直接可见 | AF_XDP 旁路，需镜像 TAP（[15](15-operations-runbook.md)） |
| 典型用途 | 本地开发 / Mac/Linux 一键构建 / 协议一致性对照 | 生产高吞吐 |

> `peerAddr` 仍**不在** `isSocketApi` 的 23 项里（刻意保持“可选能力方法”）：
> 双后端通过 ABI 能力协商（bit36）补齐 zlstack IPv4 供数；旧 daemon 与 IPv6 仍走身份未知路径
> （见 [16](16-known-limitations.md) §2.10/§2.12）。

## 7. 门禁与验证

```bash
cd zlcore && ./scripts/gate/ci_gate.sh          # 5 步 fail-closed 本地门禁
```

| 步骤 | 内容 |
|------|------|
| 1/5 | `zig fmt --check src build.zig`（全仓已格式收口，新增/改动必须合规） |
| 2/5 | 静态依赖边界审计：严禁 `@import("zlink")`（剔除说明性注释行后裁决） |
| 3/5 | POSIX 后端全量测试 `zig build test` |
| 4/5 | zlstack 后端全量测试 `zig build test -Dbackend=zlstack` |
| 5/5 | `ReleaseFast` 生产构建完整性 |

P0 文档列出的三条痛点中，**痛点 2（`protocols/udp.zig` 硬编码 `@import("../backends/zlstack/socket.zig")`）已修复**：
现版本 [protocols/udp.zig](../../zlcore/src/protocols/udp.zig) L20–23 同样按 `build_options.enable_zlstack`
在 `backend_socket` 上分流，并在 L14 保留边界禁令注释（正是 ci_gate 需要剔除的那一行）。
其余两条（契约镜像完整性、抽象税顾虑）由 §2 的 comptime 检查器与 §1 的单态化分流回应。

## 相关页面

- [03-跨进程 ABI 契约](03-abi-contract.md)（zlcore 所依赖的契约层）
- [06-端到端调用时序](06-end-to-end-flows.md)（zlcore 侧调用链）
- [10-应用接入：zlwebserver 与 zlquic](10-applications.md)
- [16-生态级已知限制](16-known-limitations.md) §3（`peerAddr` 等未接线项）

## 编写依据

- 分流与门控：`zlcore/src/lib.zig` L1–120、`zlcore/build.zig` L7/L20–39/L65–67/L97。
- 契约检查：`zlcore/src/traits/socket.zig` L23/L40–90/L195–240、`traits/event_loop.zig` L52、
  `impl/posix/socket.zig` L1087–1088、`backends/zlstack/socket.zig` L127–128。
- 后端组织：`backends/zlstack/` 34 个文件（2026-12-31 实测）；新增 `shard_direct_tx.zig`、`ipc_client_accept.zig`、`ipc_client_ext.zig`、`shm_lend.zig`、`udp_lease.zig`、`dns_*`、`context.zig` 等。
- provider 注入：`impl/quic/quic_crypto.zig` L1–30。
- 差异：`backends/zlstack/socket.zig` `peerAddr()`（v2 能力协商后 IPv4+IPv6 缓存 / 未协商旧 daemon 为 null）、`traits/socket.zig` 契约；TX 路径在 zlstack 后端强制 Shard-Direct（`shard_direct_tx.zig`，缺失 `NEG_CAP_SHARD_DIRECT` 时 `initRuntime` 失败，无旧 TX ring 回退）。
- 门禁：[zlcore/scripts/ci_gate.sh](../../zlcore/scripts/ci_gate.sh) L4–65；编译期契约检查见 [traits/socket.zig](../../zlcore/src/traits/socket.zig)。
