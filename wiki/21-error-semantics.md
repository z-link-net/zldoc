# 21 错误码与故障传播（跨进程）

> **文档状态：CURRENT（2026-12-31 源码核查）**
> 本页回答一个问题：一个失败从 daemon 里出来，到 App 拿到返回码、到值班看到退出码，中间被改写了几次、在哪一层丢了信息。
> 结论：**错误码的"值"只有一个真相源**（没有镜像枚举），但**解码方式**在几条路径上保真度不同——
> 控制面满保真、数据面有损、前向兼容已设防（未知码降级为可识别错误，不再 trap）。
> 凡"同一个故障两种表现"的排障困惑，多半落在 §4。

## 1. 一页结论

1. **真相源唯一**：`zlstack-abi/src/error.zig` 的 `Error` 枚举，15 个值（`0`、`-1..-13` 与 `-99`；2026-12 新增 `DNS_NOT_CONFIGURED = -13`）；C 宏在
   `zlstack-abi/include/zstack_abi.h` L95–108。zlstack 侧的 `ZlResult` 与 `fromZigError` 都是**别名**
   （`zlstack/src/abi/c_api.zig` L19/L23），不是第二套枚举——这一点做过专门收口（`error.zig` L50 注释）。
2. **控制面（IPC）满保真**：12 个响应结构体**全部**带 `status: i32`，daemon 用 `@intFromEnum(zabi.Error.*)` 填；
   zlcore 的 `mapIpcError` 做了 13 个错误码到 13 个 Zig error 的**一对一**映射，语义不丢。
3. **数据面（C 快路径）有损**：`direct_socket.send/recv` 把 13 个码**压成 4–5 个** Zig error，
   `NO_MEMORY`/`TIMED_OUT` 之类落进 `SendFailed`/`RecvFailed` 兜底——这是"日志里只有 SendFailed"的根因。
4. **前向兼容已设防（P1，已于 2026-10-31 修复）**：ABI 规则允许 append 新码（`error.zig` L7–8），
   旧客户端收到新码曾是 Debug/ReleaseSafe 下 trap、ReleaseFast 下 UB。现在解码改走
   `std.enums.fromInt` 逐值比对：未知码在控制面降级为 `error.IpcUnknownStatus`（原值留存 + `warn`），
   在数据面归入 `SendFailed`/`RecvFailed`——有损但**可控**。详见 §4.2。

## 2. 错误码真相源

`zlstack-abi/src/error.zig` 的三条不变式（L4–8）：`0` 是成功、负数是错误、**值永不复用**（deprecated 保留原值，扩展只 append）。

| 值 | 变体 | 源码注释的语义 | C 宏（`zstack_abi.h`） |
|----|------|----------------|------------------------|
| `0` | `SUCCESS` | 操作成功 | `ZLSTACK_SUCCESS` |
| `-1` | `WOULD_BLOCK` | 操作会阻塞，需重试 | `..._WOULD_BLOCK` |
| `-2` | `BAD_FD` | 非法 fd/handle | `..._BAD_FD` |
| `-3` | `NO_MEMORY` | 内存不足 | `..._NO_MEMORY` |
| `-4` | `INVALID` | 参数无效 | `..._INVALID` |
| `-5` | `NOT_SUPPORTED` | 操作不支持 | `..._NOT_SUPPORTED` |
| `-6` | `BACKEND_UNAVAILABLE` | 后端不可用 | `..._BACKEND_UNAVAILABLE` |
| `-7` | `CONN_RESET` | 对端重置（ECONNRESET） | `..._CONN_RESET` |
| `-8` | `TIMED_OUT` | 超时（ETIMEDOUT） | `..._TIMED_OUT` |
| `-9` | `CONN_REFUSED` | 连接被拒（ECONNREFUSED） | `..._CONN_REFUSED` |
| `-10` | `ADDR_IN_USE` | 地址/端口占用（EADDRINUSE） | `..._ADDR_IN_USE` |
| `-11` | `CLOSED` | 已关闭/管道破裂（EPIPE） | `..._CLOSED` |
| `-12` | `BUFFER_TOO_SMALL` | 空间不足（ENOBUFS/EMSGSIZE） | `..._BUFFER_TOO_SMALL` |
| `-13` | `DNS_NOT_CONFIGURED` | daemon 尚未配置 DNS 服务器（`get_dns_config`/DNS 解析不可用） | `..._DNS_NOT_CONFIGURED` |
| `-99` | `UNKNOWN` | 兜底，**不重新分配值** | `..._UNKNOWN` |

- C 侧类型是 `typedef int zlstack_error_t`（`zstack_abi.h` L93），与 `enum(c_int)` 同宽；`error.zig` L105–107 有 `@sizeOf` 断言。
- `fromZigError` 是**唯一**的 Zig error → 码的入口：当前映射 12 个已知 error（`-13` 由 daemon 显式构造，不在 `fromZigError` 分支），其余一律 `UNKNOWN`。因此**不会产生值表以外的码**——这是前向兼容的反面：老客户端不会收到“奇怪的新码”，除非 daemon 是新版本。
- 值表自身受单测覆盖：L83–103 逐值断言 14 个常量，L71–81 断言与 C 宏同名值。但**头文件与 enum 之间没有机械校验**（§4.4）。

### 2.1 调用方策略（头文件里的 6 条，不只是码表）

`zstack_abi.h` L703–712「Error Handling Policy (v1 Contract)」写明了 6 条，这里挑出最常被违反的 5 条（第 4 条 `BACKEND_UNAVAILABLE` 的处理见 §5）：

| # | 策略原文（摘要） | 为什么容易踩 |
|---|------------------|--------------|
| 1 | 错误码**永不**自动重试，由调用方决定 | 期望库内重试的调用方会看到突如其来的 `-1` |
| 2 | `WOULD_BLOCK` **不是真错误**，应 spin/yield/select | 把它计入失败率会得出错误结论 |
| 3 | `BAD_FD` 通常意味着句柄已关闭，**应丢弃** | 重试同一个 conn 只会持续拿到 `-2` |
| 5 | 实现**不**在错误时修改任何 `out_*` 参数（除显式定义） | 出错后读 `out_*` 是未定义内容，不是"上次的值" |
| 6 | **未导出 `strerror` 符号**，调用方自备错误码→文本映射 | 想直接打印可读错误只能自己写表；**CLI 写的却是 errno 表**（§3.5），两套词表不重叠 |

## 3. 传播链：三段 + 一个退出码

### 3.1 daemon → IPC（`status` 字段）

- `zlstack-abi/src/ipc.zig` 共 **12 个 `*Resp` 结构体，12 个都带 `status: i32`**；填充点形如
  `resp.status = @intFromEnum(zabi.Error.fromZigError(err))`（`zlstack/src/ipc/uds/accept.zig` L177/L275、
  `register.zig` L246、`bind.zig` L311…），成功路径直接写 `SUCCESS`。
- 所以**控制面上的错误语义是满的**：daemon 内部是 `error.OutOfMemory` 还是 `error.ConnectionRefused`，
  在线上报文里分得清（分别落到 -3 与 -9）。

### 3.2 zlcore 解码（13 ↔ 13 一对一）

- 调用点先判 `resp.status != 0`，非 0 时关掉已收到的 fd 再抛错（`zlcore/src/backends/zlstack/ipc_client_conn.zig` L29–33）。
- `mapIpcError`（同文件 L109–134）把 13 个码映射成 13 个语义对等的 Zig error（`.NO_MEMORY → error.OutOfMemory`、
  `.CONN_REFUSED → error.ConnectionRefused`…），`.SUCCESS => unreachable`（调用点已保证非 0）。
- 第 14 种情况是**本版本不认识的新码**：L110 用 `std.enums.fromInt` 逐值比对，未命中就返回
  `error.IpcUnknownStatus`，同时把原值存进 `unknown_status_value`（L111–112）并打一条 `warn`（L113），
  原值可经 `lastUnknownIpcStatus()`（L99–102）取回。因此旧客户端只是"多一个可识别的错误"，不再 trap。
- 这条链是**排障时唯一"信息完整"的路径**：IPC 层看到什么，应用层就能看到什么。

### 3.3 C 门面（同一条错误，三种返回形态）

| 形态 | 示例 | 判别方式 |
|------|------|----------|
| `zlstack_error_t`（= `int`） | `zstack_engine_create`、`zstack_buf_release` | 直接与 `ZLSTACK_*` 宏比较 |
| `i32` 但语义是"正数=字节数 / 负数=错误码" | `zstack_send`/`zstack_recv`（`client.zig` L871–904） | **看符号**；`len>0` 时返回 0 被转成 `CONN_RESET`（L882–886） |
| `int32_t` 的旧式 POSIX 预期 | 调用方常写 `if (n < 0) perror(...)` | ⚠️ 这里**不是 errno**，`perror` 会打印错误文本 |

- 前缀已写出时 `zstack_send` 返回**已发字节数**（L879），调用方必须自己比对 `len` 才知道是否部分写。
- SDK 头文件本身不复制错误码：`zlstack-sdk/include/zlstack.h` L25 是 `#include <zstack_abi.h>`（统一真相源）。

### 3.4 CLI 退出码（脚本唯一可依赖的契约）

`zlstack-cli/src/main.zig` L415–422 定义 4 个码，且**没有 `exit(1)`**（`grep -c 'process.exit(1)'` → 0）：

| 码 | 常量 | 含义 |
|----|------|------|
| `0` | `EXIT_OK` | 正常 |
| `2` | `EXIT_DAEMON_UNREACHABLE` | 全部遥测查询失败（daemon 不可达） |
| `3` | `EXIT_DEGRADED` | 至少一个查询失败，视图降级 |
| `4` | `EXIT_USAGE` | 用法/参数错误 |

逃逸的 Zig error 会被 `catch` 归一成契约码（L425–426 注释写明"旧实现 `main() !void` 逃逸时由 runtime 返回 1，脚本无法区分"），`runMain` 的兜底写的是 `EXIT_DEGRADED`（L427–430）——
这在生态里是**唯一**把"进程失败语义"写进契约的地方。

`--json` 模式下，致命错误输出结构化信封（`views.printJsonError`），脚本无需解析文本：

```json
{"schema":"zlstack.cli/v1","command":"telemetry","ts_ms":...,"data":{
  "status":"error",
  "error":{"code":"daemon_unreachable","message":"...","errno":2,"exit_code":2}
}}
```

`code` 是稳定字符串（`daemon_unreachable` / `runtime_not_initialized` /
`unknown_command` / `usage` / `internal_error`），`errno` 是 POSIX 数值，`exit_code`
与进程退出码一致。

部分降级（`EXIT_DEGRADED`）的策略是：**stdout 只保留已成功的数据视图，不注入 error 对象**；
JSON 模式额外向 **stderr** 写一条 `status=degraded` 的结构化信封：

```json
{"schema":"zlstack.cli/v1","command":"telemetry","ts_ms":...,"data":{
  "status":"degraded",
  "error":{"code":"degraded","message":"partial telemetry failure","errno":0,"exit_code":3}
}}
```

这样脚本可继续解析 stdout，失败程度由退出码 3 + stderr 结构化摘要共同表达。

### 3.5 管理面：另一套语义，不复用错误码

管理面（`zlstack/src/observability/mgmt_server.zig`）走 UDS 上的 HTTP：Prometheus 文本（L187）或
`HTTP/1.1 200 OK ... OK`（L194）、`404 Not Found`（L196）。**没有 `status` 字段、也没有 `ZLSTACK_ERROR_*`**。

更关键的是 **CLI 的错误文案面向的是第三套词表——POSIX errno**：
`zlstack-cli/src/client.zig` 的 `describeErrno`（L60–78）与 `describeFileErrno`（L81–96）都是
`switch (e: std.os.linux.E)`，例如 `.NOENT` → 「套接字文件不存在（daemon 未启动或路径配置不一致）」、
`.CONNREFUSED` → 「连接被拒绝」。报错行还直接打印 `errno={d}`（`main.zig` L831、L1304）。

同一件事的三种词表：

| 层 | 词表 | 典型值 | 谁会说 |
|----|------|--------|--------|
| ABI / 数据面 | `ZLSTACK_ERROR_*` | `-4` `-6` `-11` | C/SDK 调用方、daemon 的 `status` |
| 语言层 | Zig `error.X` | `error.InvalidArgument` | zlcore / zlink 内部 |
| 运维面 | POSIX `errno` | `ENOENT` `ECONNREFUSED` | CLI 文案、日志、值班看到的 |

后果：同一个故障在数据面是 `-6`、在 CLI 是退出码 `2` + `errno=2`（ENOENT）、在管理面是 `404`/一段文本——
**跨面排查没有公共词表**，只能靠人对照（§4.6）。

## 4. 退化点与风险

| # | 级别 | 现象 | 坐标 | 后果与判定 |
|---|------|------|------|------------|
| 4.1 | **P1** | 数据面把 13 个码压成 4–5 个 | `zlcore/src/backends/zlstack/direct_socket.zig` L112–131（`send` + `classifySendRc`：WOULD_BLOCK/BAD_FD/CLOSED/NO_MEMORY，其余 `SendFailed`）、L149–164（`recv` + `classifyRecvRc`：少 NO_MEMORY，其余 `RecvFailed`） | 热路径日志出现 `SendFailed` 时**无法判断**是 `-8` 超时还是 `-12` 缓冲不足。精确原因只能从 daemon 侧计数器/日志反查。控制面同名字段却是满保真的（§3.2）——差异本身就是坑 |
| 4.2 | ~~P1~~ **已修复**（2026-10-31） | 解码未做范围校验（登记于 2026-10-30） | 修前：`ipc_client_conn.zig` L91 `@enumFromInt(status)`；`direct_socket.zig` L115/L146 同式。修后：`std.enums.fromInt` + `orelse`——`ipc_client_conn.zig` L110 → `error.IpcUnknownStatus`（原值留存在 L111–112，L99–102 可读回）；`direct_socket.zig` L122/L156 → `SendFailed`/`RecvFailed`。回归用例：`ipc_client_conn.zig` L138/L157、`direct_socket.zig` L284/L293，经 `zlcore/src/zlstack_backend_test.zig` L19/L22 引入 | `Error` 是穷尽枚举（无 `_` 兜底），ABI 允许 append，旧客户端收到 `-13` 之类原本会 trap/UB；现在统一降级为可识别错误。`cd zlcore && zig build test` → **161/161**（Debug 与 `-Doptimize=ReleaseFast` 均绿）。**同类写法已排查**：`ipc_client.zig` L211/L220、`udp.zig` L83、`event_queue.zig` L258 仍用 `@enumFromInt`，但输入是本进程 `std.atomic.Value(u8)`（`runtime.zig` L12，只由本进程 `store(@intFromEnum(...))` 写入），不构成前向兼容风险 |
| 4.3 | **P2** | `zig-out/include/zstack_abi.h` 是**旧副本** | 实测 `grep -c '^#define ZLSTACK_ERROR_'`：`include/` → **13**，`zig-out/include/` → **7**（缺 -7…-12）；`zlstack-abi/build.zig` L37 只是 `installFile` 拷贝，没有生成步骤 | 读到 `zig-out/` 那份会以为 ABI 只有 7 个错误码。**真相源是 `include/`，`zig-out/` 是构建产物**——与 `zlstack.toml` 之于配置同理（[18](18-doc-navigation.md) §4） |
| 4.4 | ~~P2~~ **已修复**（2026-12-06） | — | 错误码/事件码/能力位由清单生成；`contract_test.zig` 逐项断言枚举值与生成常量一致，CI 运行 `generate.py --check` | 改清单后重新生成即可，手改生成物会被 CI 拒绝 |
| 4.5 | ~~P2~~ **已修复**（2026-12-06） | — | 四种绑定改为消费生成的 `*contract*` 文件（Python/Node/Rust/Go） | 新增错误码/事件码自动出现在绑定侧；`generate.py --check` 防漂移 |
| 4.6 | **P3** | 三套词表不互通 | §3.5：`ZLSTACK_ERROR_*`（ABI）/ Zig `error` / POSIX `errno`（CLI 文案） | 值班按 CLI 退出码定位到 `2` 后用 `curl --unix-socket` 复现，得到的是 HTTP 200 + 文本，**看不到错误码**；反向也不成立。CLI **从不打印 `ZLSTACK_ERROR_*`**（只打印 `errno=` 与自己写的 errno 文案） |

## 5. 排障速查

| 你看到的 | 真实含义 | 下一步 |
|----------|----------|--------|
| `-1` 循环出现 | `WOULD_BLOCK`：**不是错误**，是"该重试" | 不要计入失败率；按 §2.1 策略 2 改成 spin/yield/select |
| `-2` | `BAD_FD`：句柄已失效 | 丢弃句柄；不要重试同一个 conn（§2.1 策略 3） |
| `-6` | `BACKEND_UNAVAILABLE`：当前后端不可用 | 查 `backend_effective_mode` 与 `zlstack_doctor.sh`；必要时切后端（[07b](07b-backend-selection.md)） |
| `error.SendFailed`（Zig 侧） | 数据面**已丢失**真实码 | 去 §4.1 的映射点核对可能来源（`-8/-9/-12/…`），或从 daemon 侧日志/计数器反查 |
| `error.IpcUnknownStatus`（Zig 侧） | 收到**本版本未定义**的状态码，通常意味着 daemon 比客户端新 | 看同次 `warn` 里的原始数值（`mapIpcError: unknown IPC status -13（daemon 与 zlcore 版本不一致？）`）；对齐两侧版本，或在 ABI 里按 append-only 规则补码（§4.2） |
| 0 但数据没发出去 | `zstack_send` 的部分写：返回的是**已发字节数** | 比对 `len`；`len>0` 时返回 0 已被转成 `-7`（`client.zig` L882–886） |
| CLI 退出码 `2` | daemon 不可达 | 先确认 socket 路径（unit 与 CLI 候选路径不一致，[16](16-known-limitations.md) §6.1），再查进程 |
| CLI 退出码 `3` | 部分视图降级，**不是**全失败 | 逐条重跑失败的那个视图；退出码 `3` 本身不代表 daemon 挂了 |
| CLI 打印 `errno=2` 但 ABI 码对不上 | `errno=2` 是 `ENOENT`（**POSIX**），不是 `ZLSTACK_ERROR_*` 的 `-2`（`BAD_FD`） | 按 §3.5 的三套词表对照；`describeErrno`（`client.zig` L60–78）给出的是文件/套接字层原因 |
| `perror` 打出莫名文本 | 把错误码当 errno 用了 | 本生态的负值是 `ZLSTACK_ERROR_*`，不是 `errno`（§3.3） |

## 6. 编写依据

| 主张 | 坐标 / 复现命令 |
|------|-----------------|
| 14 个错误值、0/负值/不复用三条规则 | `zlstack-abi/src/error.zig` L4–8、L13–41；`grep -c '^#define ZLSTACK_ERROR_' zlstack-abi/include/zstack_abi.h` → 13（+ `ZLSTACK_SUCCESS` = 14） |
| C 侧类型与宏 | `zlstack-abi/include/zstack_abi.h` L93（`typedef int`）、L95–108（14 条宏）；`error.zig` L105–107 `@sizeOf` 断言 |
| 无镜像枚举 | `zlstack/src/abi/c_api.zig` L19 `pub const ZlResult = zabi.Error;`、L23 `fromZigError = zabi.Error.fromZigError` |
| 12 个响应全部带 status | `grep -c 'status: i32' zlstack-abi/src/ipc.zig` → 12；`grep -c '^pub const .*Resp = extern struct' zlstack-abi/src/ipc.zig` → 12 |
| daemon 填充点 | `accept.zig` L17/L177/L190/L275、`register.zig` L246/L261/L296/L325/L352、`bind.zig` L303/L308/L311、`handoff.zig` L10/L52/L56 |
| zlcore 一对一映射 + 未知码降级 | `zlcore/src/backends/zlstack/ipc_client_conn.zig` L29–33（判 status）、L109–134（`mapIpcError`：L110 `std.enums.fromInt`、L111–113 存原值 + warn、13 分支 + `SUCCESS => unreachable`）、L99–102（`lastUnknownIpcStatus`） |
| 数据面压缩 | `zlcore/src/backends/zlstack/direct_socket.zig` L112–116 / L122–131（`send` + `classifySendRc`）、L149–152 / L156–164（`recv` + `classifyRecvRc`） |
| 前向兼容回归用例 | `ipc_client_conn.zig` L138（13 值逐值）、L157（`-13/-100/INT_MAX`）；`direct_socket.zig` L284、L293；引入点 `zlcore/src/zlstack_backend_test.zig` L19/L22；复现：`cd zlcore && zig build test`（161 tests）与 `zig build test -Doptimize=ReleaseFast` |
| C 门面返回形态 | `zlstack-sdk/src/client.zig` L871–889（`zstack_send`：部分写返回 `off`、0 转 `CONN_RESET`）、L896–904（`zstack_recv`）；`zlstack-sdk/include/zlstack.h` L25 |
| CLI 退出码契约 | `zlstack-cli/src/main.zig` L415（契约注释）、L416 `EXIT_OK`、L418 `EXIT_USAGE`、L420 `EXIT_DAEMON_UNREACHABLE`、L422 `EXIT_DEGRADED`、L427–430 兜底归 `EXIT_DEGRADED`；`grep -c 'process.exit(1)'` → 0 |
| 6 条调用方策略 | `zlstack-abi/include/zstack_abi.h` L703–712「Error Handling Policy (v1 Contract)」 |
| 管理面不复用错误码 | `zlstack/src/observability/mgmt_server.zig` L187（Prometheus 文本）、L194（`OK`）、L196（`404`） |
| CLI 的 errno 词表 | `zlstack-cli/src/client.zig` L60–78（`describeErrno`）、L81–96（`describeFileErrno`），均为 `std.os.linux.E`；报错行 `main.zig` L831、L1304 打印 `errno={d}` |
| `zig-out` 副本陈旧 | `grep -c '^#define ZLSTACK_ERROR_' zlstack-abi/zig-out/include/zstack_abi.h` → 7（vs `include/` 13）；`zlstack-abi/build.zig` L37 为 `installFile` 拷贝 |
| 无值一致性门禁 | `grep -c 'run_stage ' zlstack-abi/scripts/ci_gate.sh` → **6**；阶段 L69 `diff_check`、L73 `build_and_test`、L77 `c_abi_probes`、L91 `boundary_audit`、L102 `header_standalone`、L107 `provider_matrix` |
| 绑定镜像常量 | `zlstack-sdk/bindings/nodejs/zlstack.js` L13–25；`bindings/rust/src/lib.rs` L14–26、L945 |

## 相关页面

- [03 跨进程 ABI 契约](03-abi-contract.md)——类型布局与防漂移机制（错误码是同一套 ABI 纪律的一部分）
- [04 控制面：UDS 与管理协议](04-control-plane-ipc.md)——报文结构与 fd 传递
- [11 接入工具链](11-sdk-and-cli-toolchain.md) §8.3——CLI 退出码契约的对外承诺
- [16 生态级已知限制](16-known-limitations.md) §2.7——`Set_*` 已收口；绑定常量由清单生成
- [20 配置项接线全表](20-configuration-wiring.md)——同一套"声明有、消费无"的排查方法论
- [19 术语表](19-glossary.md)——`fail-closed` / `fail-open` 的判定口径
