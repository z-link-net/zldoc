# 11 接入工具链：zlstack-sdk 与 zlstack-cli

> **文档状态：CURRENT（2026-12-31 源码核查；含 SDK 错误清理与 CLI 视图重命名/O_NOFOLLOW）**
> 本页写生态的两个**外围工具仓**：`zlstack-sdk`（非 Zig 语言的接入面）与 `zlstack-cli`（运维观测面）。
> 两者都不在数据路径上：SDK 是 C ABI 门面的实现者与转发者，CLI 是管理面 UDS 的纯客户端。
> 单仓内部细节以各自 wiki 为准（[zlstack-cli 17 页](../../zlstack-cli/docs/wiki/Home.md)）。

## 1. 一句话定位与依赖边

| 仓 | 规模 | 依赖（`build.zig.zon`） | 在链路中的位置 |
|----|------|--------------------------|----------------|
| zlstack-sdk | `src/` 21 文件 3,615 行；顶层测试 41 命名 + 1 匿名；`bindings/` 5 语言（2026-12-21 移除 `UnsupportedUdpOwnershipProtocol` 错误日志分支） | `zlstack_abi`（`.path = "../zlstack-abi"`）、`zlcore`（`.path = "../zlcore"`） | 应用 ↔ **libzlstack_sdk.so** ↔ zlcore ↔ daemon |
| zlstack-cli | `zlstack-cli/src/` 17 个顶层文件 5,602 行 + `src/views/` 25 文件 7,916 行；`src/` 合计 47 文件 14,805 行，178 命名 + 2 匿名测试（2026-12-31） | `zlstack_abi` | 运维 ↔ **管理面 UDS** ↔ daemon（[04](04-control-plane-ipc.md) §3） |

两个方向性事实：

- SDK **不依赖 zlstack**（不链 `libzlstack`，除下方 §5 的兼容测试步骤外），它把 C ABI 符号**自己实现一遍**，
  落地动作全部委托给 zlcore 的门面（`const sock = zlcore.impl.socket`，[client.zig](../../zlstack-sdk/src/client.zig) L9–12）。
- SDK 构建时**强制** zlcore 走 zlstack 后端：
  `b.dependency("zlcore", .{ .backend = @as(Backend, .zlstack) })`（[build.zig](../../zlstack-sdk/build.zig) L14–18）——
  门面选型权在 SDK 手里，应用侧无需再传选项。

## 2. SDK 的两层结构：声明层 + 实现层

[lib.zig](../../zlstack-sdk/src/lib.zig) 把模块分成三组，其中「v1 ABI 4 类标准 API」是推荐入口：

| 类 | 模块 | 行数 | 符号（声明层） |
|----|------|------|----------------|
| types | `types.zig` | 149 | 从 zlstack-abi **re-export**（错误码 14 个、`zlstack_handle_t = u64`、`Event`/`Config` 别名） |
| lifecycle | `lifecycle.zig` | 48 | `zstack_engine_create/destroy`、`is_initialized/is_running/get_state`、`signal_shutdown`、`wait_for_shutdown`、`on_shutdown` |
| poll | `poll.zig` | 40 | `zstack_poll_one/poll/poll_on/poll_batch/drive_once/drive_until_event` |
| buffer | `buffer.zig` | 32 | `zstack_buf_release(_batch)`、`buf_pool_size/available`、`buf_capacity`（注释固定 2048） |
| config_set | `config_set.zig` | 39 | `set_log_level/logger/cpu_affinity/numa_node/max_connections/close_timeout/poll_timeout` |
| 阶段二 | `zerocopy.zig`(24) / `poller.zig`(24) | 48 | `recv_zerocopy`、`buf_release_slice(_batch)`、`alloc_tx_buf`、`send_commit`；`poller_create/add/del/destroy`、`poll_events` |

观测入口：`zstack_get_socket_stats(zstack_socket_stats_t*)` 由 `client.zig` 导出，返回 40B
append-only 快照，包含 `tx_partial_writes` 与 accept 三层命中计数
（`accept_from_control_ring` / `accept_from_uds`；`accept_from_shm_ring` 恒为 0，保留给已发布结构）。
四种绑定均已封装：Rust `ZlstackEngine::get_socket_stats()`、Go `GetSocketStats()`、
Python `Zlstack.get_socket_stats()`、Node `getSocketStats()`。

这些文件全部是 **`pub extern fn` 声明**，逐文件头注释写明「Declarations only. libzlstack provides these C ABI symbols」。
真正的实现原集中在 `client.zig`；2026-12 已拆出 `engine_lifecycle.zig`、`ffi_hooks.zig`、`dns_ops.zig`、
`udp_ops.zig`、`poll_runtime.zig`、`legacy_abi.zig`、`spinlock.zig`、`clock.zig` 等模块，
`client.zig` 保留导出面与门面逻辑。

> ⚠️ 因此 SDK 有**两种消费姿态**，读代码时容易混淆：
> - **原生 IPC 姿态**（默认）：链 `libzlstack_sdk.so`，符号由 `client.zig` 提供 → 走 UDS + HugePage SHM 到 daemon；
> - **embedded 姿态**：链 `libzlstack`（daemon 同进程的运行时实现库），符号由 zlstack 侧提供。
>   build.zig L121 注释明确「Embedded-provider consumers deliberately link libzlstack.
>   Native IPC consumers are checked independently by test-c-sdk above」——两条路径**各有独立测试步骤**。

`lib.zig` L23–38 还留下一段**已物理删除的历史 API** 清单（P2 收敛决策：v1.0 不保留兼容代码）：

| 旧模块 | 旧符号族 | 迁移到 |
|--------|----------|--------|
| `runtime` | `zlstack_init/start/stop/deinit` | `lifecycle` |
| `tcp` | `zlstack_tcp_listen/accept/send/recv` | zlstack-abi C API |
| `udp` | `zlstack_udp_*` | zlstack-abi C API |
| `observability` | `zlstack_wait_events/reap/peek` | `poll` |
| `c_api` | 统一 facade | 各子模块直接 import |

## 3. 符号前缀契约：`zstack_*` 是门面，`zlstack_*` 是内部钩子

[client.zig](../../zlstack-sdk/src/client.zig) L512–519 的注释是一条硬规矩：

```text
注意：本组 zlstack_* 符号是 daemon↔zlcore 直链接内部契约（规范实现见
zlstack/src/abi/zlstack_hooks.zig，此处仅为 libzlstack_sdk.so 满足同一链接要求）。
它们**不是**公开 API 面；公开面统一为 zstack_* 前缀（与 zlstack-abi/include/zstack_abi.h 声明一致），
不得新增 zlstack_* 门面别名。
```

所以 SDK 里能看到两组风格不同的符号并存，职责完全不同：

| 组 | 例子 | 性质 |
|----|------|------|
| 公开门面 | `zstack_engine_create`、`zstack_send`、`zstack_poll_events` | 进 `zlstack.h` / `zstack_abi.h`，跨语言契约 |
| zlcore 后端钩子 | `__zlstack_runtime_ready`、`zlstack_reap_on`、`zlstack_reap_on_batch`、`zlstack_drive_once`、`zlstack_ipc_close_conn` | **Dummy 实现**（多为直接 `return 0` / 空体），只为让 `libzlstack_sdk.so` 满足 zlcore zlstack 后端的链接要求（规范实现在 daemon 侧） |

## 4. 链接产物与构建选项

```bash
cd zlstack-sdk && zig build                      # 产出 zig-out/lib/libzlstack_sdk.so + 两个头文件
zig build test --summary all                     # Zig 测试 + test-c-sdk + test-c-abi
zig build -Dsdk-version=0.2.0                    # 版本单一真相源
zig build -Dzlstack-lib-dir=../zlstack/zig-out/lib example-c   # embedded 姿态才需要
```

| 事实 | 证据 |
|------|------|
| 库名 `zlstack_sdk`（dynamic），**刻意区别于** zlstack 的运行时实现库 | build.zig L43–48 |
| 安装**两个**头文件：`include/zlstack.h`（148 行，SDK 自有门面）+ `../zlstack-abi/include/zstack_abi.h` | L56–60 |
| `-Dsdk-version` 默认 `0.2.0`（与 `build.zig.zon` `.version = "0.2.0"` 对齐），折算为 `major*10000+minor*100+patch`；`api_version` 固定 `1` | L30–40 |
| `zstack_get_sdk_version()` / `zstack_get_api_version()` 直接读 build_options，**消除硬编码** | L31 注释 + client.zig L583–592 |
| `bundle_compiler_rt = true`，保证 C 调用者能解析全部符号 | L51 |
| 未传 `-Dzlstack-lib-dir` 时，`test-c` / `test-c-daemon` / `example-c` 三步直接 `b.addFail(...)` 并给出可复制的补救命令 | L113–120（fail-closed，不静默跳过） |

## 5. ABI 漂移防线（SDK 侧的三层）

第一层是 [abi_drift_test.zig](../../zlstack-sdk/src/abi_drift_test.zig)（79 行，`lib.zig` L64–65 用 `comptime { _ = @import(...) }` 强制注册）：

| 测试 | 断言内容 |
|------|----------|
| `SDK is declaration-only...` | **反向断言**：若 root 里出现 `zig_api` 符号即 `@compileError`——防止 SDK 偷偷长出实现面；同时校验 4 类 API 的代表符号都还在 |
| `drift: SDK error codes match zstack_abi` | 14 个错误码逐一 `expectEqual(@intFromEnum(zabi.Error.X), types.ZLSTACK_X)`（值域 `0 / -1…-12 / -99`，与 [error.zig](../../zlstack-abi/src/error.zig) L15–41 一致） |
| `drift: handles and structs use the ABI types` | `handle_t` 8B；`Event`/`Config` 的 `@sizeOf` 与 `@offsetOf("event_type"/"workers")` 全部对齐 |
| `drift: event type aliases ABI including reset` | `EventType` 是同一类型；`reset = 8`（独立于 `err = 5`，[event.zig](../../zlstack-abi/src/event.zig) L17–26） |
| `drift: Phase 2 zero-copy and poller declarations exist` | 6 个 `@hasDecl` + `ZlstackBuf` 必须 32B（两侧都验） |

第二层是 C 侧 `static_assert`：`zig build test-c-abi`（[tests/c_abi_smoke.c](../../zlstack-sdk/tests/c_abi_smoke.c)，`-std=c11 -Werror`）
校验头文件里的结构体尺寸/对齐；`zig build test-c-sdk`（`tests/c_sdk_provider.c`）在**无 daemon**条件下验证「未初始化 / null 参数」契约。

第三层是本地门禁 `scripts/gate/ci_gate.sh` 的 **9 个 GATE**：

| GATE | 内容 | 关键性 |
|------|------|--------|
| 1/9 | 禁止 `@import("zlink")`（`grep -rn` on `src/`） | 边界（[02](02-architecture-and-dependencies.md) §3.3） |
| 2/9 | `zig build` + `zig build test --summary all` | 主体 |
| 3/9 | **头文件声明的 `zstack_*` 函数 ⊆ `libzlstack_sdk.so` 导出表** | 见下 |
| 4/9 | `cargo test`（rust 主 crate + `zlstack-tokio`） | 语言绑定 |
| 5/9 | `go build` + `go vet` + `go_echo_server` + `gin_demo` 编译 | 语言绑定 |
| 6/9 | Python：`Config` 必须 56B、`Event` 64B、`ZlstackBuf` 32B，且 `is_initialized() == False` | 尺寸 + 可加载 |
| 7/9 | Node.js：`node --check` + 4 条 `grep -q` 静态契约 + 1 条 `! grep -q "reserved_0"`（禁旧字段回潮） | 事件空间同步 |
| 8/9 | Envoy filter：`cmake` 构建 + 跑 `zlstack_filter_test` | C++ 扩展 |
| 9/9 | **新 SDK vs 旧/畸形 daemon 回放**：`registration_compat.py --sdk libzlstack_sdk.so` | 混合版本矩阵 |

GATE 3 的思路值得单独记（脚本 L30–49 原文）：「杜绝**头文件承诺、库里没有**的符号撕裂」——
做法是 `grep` 出两个头文件里所有 `zstack_*(` 声明（剔除注释/`*` 行与 `_t` 类型名），与 `nm -D --defined-only` 的导出表做 `comm -23`，
差集非空即 `exit 1`，并打印缺失清单。这是**唯一能把「文档-实现」距离量化成一条命令**的门禁。

## 6. 五种语言绑定的接入方式

[bindings/README.md](../../zlstack-sdk/bindings/README.md) 给出矩阵，源码侧的落地方式各有差异：

| 语言 | 接入机制 | 定位库的方式 | 语言侧高价值封装 |
|------|----------|--------------|------------------|
| C | 直接 `#include <zlstack.h>` + 链 `-lzlstack_sdk` | 由构建系统决定 | 3 个示例：`echo_server.c`、`tcp_server.c`、`udp_echo_server.c`（Poller 分发 + 零拷贝 + UDP 原生环） |
| Rust | `build.rs` 输出 link 指令 | `$ZLSTACK_LIB_DIR` → `../../zig-out/lib` → `../../../zlstack/zig-out/lib` → `../../../zig-out/lib`，逐个探测 `libzlstack_sdk.so`/`libzlstack.so` 是否存在，全失败退回第一个候选；固定 `cargo:rustc-link-lib=dylib=zlstack_sdk` | 主 crate 997 行（RAII Buffer/Lease）；`zlstack-tokio` 独立 crate 914 行（`AsyncRead`/`AsyncWrite` 桥接，含 https/quic 示例） |
| Go | **cgo**：`#cgo CFLAGS -I../../include -I../../../zlstack-abi/include`；`#cgo LDFLAGS -L../../zig-out/lib -lzlstack_sdk -Wl,-rpath,...` | 路径写死在源文件 L4–5（相对 `${SRCDIR}`） | 586 行薄绑定 + `bindings/go/zlstacknet/`（Go 子包）（526 + 165 行）实现**标准库 `net.Listener` / `net.Conn`**（`acceptChan chan net.Conn` 缓冲 1024、独立 `reactor` 协程），Gin/Echo 与 quic-go 示例可直接换引擎 |
| Python | `ctypes`（`CDLL`） | 运行时探测 | 405 行；2048B 槽位的自动分段切片保护 |
| Node.js | `koffi` FFI（`^2.9.0`，唯一依赖） | `package.json` + 路径常量 | 单线程协作式 `setImmediate` 事件循环、优雅关闭 |

示例应用统一支持三级配置优先级（README「动态配置」节）：**环境变量 > 命令行参数 > `config.json` 回溯探测**（当前目录 → `../` → `../../`）> 内置兜底。
这让「换端口/TLS 证书」不需要改代码重编。

2026-12 的多语言绑定新增**带进度的发送**语义：背压时保留已提交前缀并返回 `bytesWritten`，
Go/Rust/Node/Python 均提供 `sendWithProgress`/等价封装；同时补齐发送提交失败时的缓冲区租约释放。
跨语言 HTTP 互操作测试也位于 `zlstack-sdk` 的测试套件。

## 7. Envoy 网络过滤器扩展

[`filters/envoy/`](../../zlstack-sdk/filters/envoy/README.md) 是唯一非 Zig/非脚本语言的**产品级**集成点（不是示例）：

```text
include/  zlstack_envoy_common.h / lease_holder.h / io_handle.h / transport_socket.h / filter.h
src/      zlstack_filter.cc            test/ zlstack_filter_test.cc
CMakeLists.txt（独立编译验证）  BUILD（Bazel，适配 Envoy in-tree/external 构建）  envoy-zlstack.yaml（部署样例）
```

桥接方式：把 Envoy 的 `Network::IoHandle` 与 `Network::TransportSocket` 接到 `zstack_recv_zerocopy` / `zstack_send_commit`，
`ZlstackLeaseHolder` 用 C++ 智能指针保证析构时归还 UMEM 槽位（对应 [05](05-shared-memory-dataplane.md) §7 的租约语义）。
README 声称「完全兼容 Envoy L7 HCM / Router / Wasm 过滤器链」——这是**接口层兼容性声明**，
Envoy 真实集成与性能数据不在本仓验证范围内（GATE 8/9 只跑 `zlstack_filter_test` 单元层），登记于 [16](16-known-limitations.md) §4。

## 8. zlstack-cli：管理面的官方消费者

CLI 与 daemon 之间走**管理面 UDS**，与业务控制面 socket 是两个端点。默认路径只有一个权威来源
（[main.zig](../../zlstack-cli/src/main.zig)）：

```zig
pub const DEFAULT_SOCK_PATH = abi.contract.paths.mgmt;
```

2026-12 起删除了 `/tmp` 等历史候选与“连字符/下划线双命名”兼容探测：未显式 `-s` 时只连
`contract.paths.mgmt`。systemd 部署若覆盖了 `ZLSTACK_MGMT_PATH`，必须用 `-s` 指向 unit 的路径
（见 [16](16-known-limitations.md) §6.1）。

### 8.1 子命令与 daemon 命令是两张表

| 表 | 条数 | 作用 |
|----|------|------|
| `COMMANDS`（`CommandSpec`） | **25** | CLI 对用户暴露的子命令，含 `alias`、`raw`（`--raw` 映射的 daemon 命令）、`handler`（`Handler` enum 分支）、`group`、`summary`、`args_hint` |
| `DAEMON_COMMANDS` | **44** | daemon 侧真实存在的命令白名单（与 `zlstack/src/observability/mgmt_server.zig` 解析分支对齐） |

`COMMANDS` 被设计成**唯一来源**：USAGE 清单、shell 补全、`--raw` 映射、分发覆盖率测试全部从它生成。
注释直述动机（main.zig L35–37）：「手抄清单曾出现 **zsh 补全 27 项 / 表 24 条** 这类靠人工对齐才没漂移的双份来源」。
`Handler` 是 enum 而非字符串，于是 `dispatchCommand` 的 switch 穷举保证「新增分支忘接视图 = 编译错误」，
「enum 里存在但无人用的死分支」由表覆盖测试判定。

`DAEMON_COMMANDS` 白名单的存在理由同样写在注释里（L225–227）：
「历史上 `conn-stats` / `cc-stats` 映射到**不存在的** `show conn-stats` / `show cc-stats`，输出恒为 `rc=2` 且被错误期望固化进测试」。
匹配函数 `daemonCommandExists` 做前缀比对并允许带参数（L270–276）。

### 8.2 分组（4 组，`CommandGroup`）

| 组 | USAGE 小节标题 | 成员（示例） |
|----|----------------|--------------|
| `panorama` | 全维度分类诊断子命令 | `top`、`flow`、`latency`、`pipeline`、`tx`、`drop`、`capacity`、`ss`、`workers`、`io-plane`、`stats`、`all`、`mirror`、`dump-parse` |
| `deep` | 增强深度诊断子命令 | `conn-stats`、`ring-depth`、`bpf-state`、`cc-stats` |
| `workflow` | 场景化一键联合诊断工作流 | `diag-latency`（latency→pipeline→tx）、`diag-drop`（drop→ss→capacity）、`diag-capacity`（capacity→pipeline→nic） |
| `utility` | 辅助命令 | `doctor`、`log-level`、`sysctl`（list/get/set）、`completion`（bash/zsh/fish） |

2026-12 新增：`sysctl` 支持查询与动态调整运行时参数（区分 `runtime` 可热改与 `restart_required`），
`completion` 由 `COMMANDS` 生成 bash/zsh/fish 补全；JSON 模式新增结构化错误输出。

视图实现散在 `src/views/` 的 25 个 `.zig` 文件里（`top/flow(nic)/pipeline/tx/drop/capacity/ss/workers/io_plane/latency/diag/doctor/bpf_state/conn_stats/ring_depth/cc_stats` 等视图 + `common*`/`json_envelope`/`view_format`/`query_transport`/`latency_*` 共享工具；2026-12-20 视图文件名统一 snake_case，如 `bpf_state.zig`），
渲染与阈值分离（`thresholds.zig` 214 行、`format.zig` 386 行、`watch_diff.zig` 450 行）。

### 8.3 退出码契约（README 承诺，脚本可依赖）

```zig
pub const EXIT_OK: u8 = 0;
pub const EXIT_USAGE: u8 = 4;                // 用法/参数错误
pub const EXIT_DAEMON_UNREACHABLE: u8 = 2;   // daemon 不可达（全部遥测查询失败）
pub const EXIT_DEGRADED: u8 = 3;             // 部分视图降级（至少一个查询失败）
```

注释说明动机（L426–427）：旧实现 `main() !void` 逃逸时由 runtime 返回 **1**，「脚本无法区分用法错/降级/内部异常」；
现在 `main` 里统一 `catch` 后 `exit(EXIT_DEGRADED)`，把 1 从语义空间里腾出来。

⚠️ 退出码面向的是**进程失败语义**，与 ABI 错误码不是同一套：CLI 报错文案里打印的 `errno=`
是 POSIX errno（`client.zig` L60–78 `describeErrno`），不是 `ZLSTACK_ERROR_*`。两者对照见
[21 错误码与故障传播](21-error-semantics.md) §3.5。

### 8.4 JSON 信封：机器可读契约的防脆设计

统一信封（[views/common.zig](../../zlstack-cli/src/views/common.zig) L816–853）共 **7 个键**：

```json
{"schema":"zlstack.cli/v1","command":"...","sample_mode":"...","truncated":false,"instance":{...},"ts_ms":1730...,"data":{...}}
```

三条不显然的规则，都写在源码注释里：

- **data 段要校验**：`isEmbeddableJson()` 只判首字符是 `{`/`[`；不合格就替换成 `{"error":"invalid_data_payload"}`。
  理由是「daemon 直通型视图最容易把文本当成结构体递进来」。
- **分配失败也不能出半截 JSON**：任何一步失败整封回落到编译期字面量 `ALLOC_FAILED_ENVELOPE`（不再碰 allocator），
  注释：「半截 JSON 比没有 JSON 更坏：消费方会把非法输出读成『字段缺失』而不是『采集失败』」。
- `truncated` 来自全局健康计数 `g_health.truncated`，与 `--watch-diff` 的 `|Δ|` 降序截断（`WATCH_DIFF_LIMIT = 40`，一屏能看完）是同一套「显式声明不完整」的取向。

### 8.5 `stats.bin` 的跨仓镜像与门禁

[shm_stats.zig](../../zlstack-cli/src/shm_stats.zig) L1–43 是全篇最有方法论价值的一段：

```text
存在理由：同一份 stats.bin 头此前在 main.zig probeShmStats（extern struct）
与 doctor.zig probeStatsFile（手写 bytes[4..6] 偏移）各写一遍，abi 一变
只会改其中一处，另一处**静默读出错值**。
上游权威定义是 zlstack 侧写入方 src/observability/stats_reader.zig；
CLI 不能跨仓 import，因此这里保留一份**带编译期布局断言**的镜像定义，
并由 scripts/gate/check_cli_daemon_key_contract.py 做跨仓一致性门禁。
```

镜像内容与断言：`MAGIC = 0x5A4C5354`（`'ZLST'`）、`VERSION = 1`、`FileHeader` 必须 16B
（magic/version/flags/snapshot_size/reserved）、`SnapshotPrefix` 必须 40B（`rx_packets / tx_packets / rx_bytes / tx_bytes / errors` 五个 u64）。
格式定性 `Format = { versioned, legacy, unknown }`，注释要求 `unknown` 时调用方**必须输出 SKIP**，
「不得把 unknown 渲染成全 0 计数（那会被读成『流量为 0』而非『读不到』）」。

跨仓门禁脚本在**上游仓**而不是本仓：`zlstack/scripts/gate/check_cli_daemon_key_contract.py`（由 `zlstack/scripts/gate/ci_gate.sh` 调用）。
这条路径值得记住——CLI 侧注释只提到文件名，找不到时应当去 `zlstack/scripts/` 下取。

### 8.6 本地与 CI 验证

```bash
cd zlstack-cli
zig fmt --check src build.zig
zig build check-version        # grep -q 断言 build.zig.zon 的 .version == src/version.zig VERSION
zig build
zig build test --summary all   # src/tests/{client_uds_test,golden,render_smoke,uds_server}.zig 共 704 行
python3 scripts/check_render_alias.py src
./scripts/cli_e2e_mock.sh      # 起 mock daemon（scripts/mock_daemon.py）做端到端子命令巡检
```

`check-version` 被**同时挂进** `test` 步骤（[build.zig](../../zlstack-cli/build.zig) L53–55），所以漏改版本号会让测试直接失败；
当前两侧一致为 `0.2.0`。CI 的 6 步与上面完全同构（`.github/workflows/ci.yml` L38–62）。
`cli_e2e_mock.sh` + `mock_daemon.py` 的意义是：**没有 root/网卡也能验证渲染与退出码**（[13](13-build-test-gates.md)）。

## 9. 需要如实登记的缺口

| # | 现象 | 证据 | 影响 |
|---|------|------|------|
| 1 | **已修复（2026-12-06）：`Set_*` 不再伪装成功** | `zlstack-sdk/src/client.zig`：日志/logger/cpu_affinity/poll_timeout 真实生效；`set_max_connections`/`set_close_timeout` 返回 `ZLSTACK_CONFIG_NOT_SUPPORTED`（`0xFFFFFFFF`）；`set_numa_node` 返回 `NOT_SUPPORTED` | daemon-owned 参数仍需配置 `zlstack.toml`；v2 可增加真实控制面下发 |
| 2 | `set_max_connections` 的「v1 只能缩小」约束不再适用 | 该 setter 现在恒返回 `ZLSTACK_CONFIG_NOT_SUPPORTED`，不修改状态 | 调用方应改用 daemon 配置 |
| 3 | **已修复（2026-12-06）：绑定常量改为清单生成** | `zlstack-sdk/bindings/{python,nodejs,rust,go}/*contract*` 由 `zlstack-abi/contract/zlstack-contract.json` 生成；`generate.py --check` 防漂移；GATE 6/7 校验 `DNS_NOT_CONFIGURED` 与事件码 | 新增错误码/事件码会同步到四种绑定，不再手工镜像 |
| 4 | Go 绑定的库路径**硬编码**在 `#cgo LDFLAGS`（`${SRCDIR}/../../zig-out/lib`），无环境变量旁路 | `bindings/go/zlstack.go` L4–5 | 与 Rust 的 4 级探测 + `$ZLSTACK_LIB_DIR` 不对称；把 SDK 装到别处需要改源文件 |
| 5 | ~~SDK 没有 GitHub Actions 工作流~~ **已补齐（2026-12）** | `zlstack-sdk/.github/workflows/ci.yml` 已存在 | 跨语言 GATE 仍需对应工具链；默认 CI 是否覆盖全部绑定以 workflow 矩阵为准 |
| 6 | SDK 声明层注释「libzlstack provides these C ABI symbols」与 client.zig 实际自实现**表述不一致** | `lifecycle.zig` L4 vs build.zig L43–48（库名 `zlstack_sdk`） | 读声明层会误判符号提供方；见 §2 的两种消费姿态 |

## 10. 选型建议（按生态现状）

| 需求 | 推荐路径 |
|------|----------|
| Zig 应用 | **直接用 zlcore 门面**（[09](09-zlcore-dual-backend.md)），不必绕 SDK——SDK 内部就是 zlcore |
| C / Rust / Go / Python / Node.js | 链 `libzlstack_sdk.so`（原生 IPC 姿态）；Go 若需融入既有生态，用 `zlstacknet` 的 `net.Listener`/`net.Conn` 平移 |
| 已上 Envoy 的服务网格 | `filters/envoy` 的 `IoHandle`/`TransportSocket` 桥接（先在 staging 验证） |
| 观测与排障 | `zlstack-cli`：先看 `top`，再按 `diag-*` 工作流收敛；机器可读一律 `-j --watch-diff` |
| 亲和性 / 连接上限 | 亲和性可用 `zstack_set_cpu_affinity`；连接上限配在 **daemon**（`zlstack.toml`），SDK setter 返回 `ZLSTACK_CONFIG_NOT_SUPPORTED` |

## 相关页面

- [zlstack-cli 项目 Wiki](../../zlstack-cli/docs/wiki/Home.md)（子命令/视图/输出契约的完整细节）
- [03-跨进程 ABI 契约](03-abi-contract.md)（`zlstack.h` / `zstack_abi.h` 背后的布局权威）
- [04-控制面与管理面 IPC](04-control-plane-ipc.md)（业务控制面 socket 与管理面 socket 的分工）
- [09-zlcore 双后端门面](09-zlcore-dual-backend.md)（SDK 转发的目标层）
- [13-构建与测试门禁体系](13-build-test-gates.md)（本页 §5/§8.6 的门禁全景）
- [15-运维与脚本入口](15-operations-runbook.md)（`zlstack/scripts/` 与 mock/回归脚本）
- [16-生态级已知限制](16-known-limitations.md) §4（工具链缺口）

## 编写依据

- SDK 分层与历史 API：`zlstack-sdk/src/lib.zig` L1–67；`src/{lifecycle,poll,buffer,config_set,zerocopy,poller,types}.zig` 全文（2026-10-31）。
- 实现层与符号契约：`src/client.zig` L1–60（EngineLifecycle）、L512–519（前缀规矩）、L543–990（导出面）、L1590–1650（`Set_*` 真实/哨兵语义）。
- 漂移测试：`src/abi_drift_test.zig` L1–79；`zlstack-abi/src/{error.zig:15-63,event.zig:17-26}`。
- 构建与产物：`zlstack-sdk/build.zig` L1–175；`build.zig.zon` L2–3（`.version = "0.2.0"`）；`include/zlstack.h`（148 行）；`tests/` 3 个 C 文件；`ls .github/workflows` 为空。
- 门禁：`zlstack-sdk/scripts/ci_gate.sh` L1–128（8 个 GATE，`grep -c "GATE [0-9]/8"` → 8）。
- 绑定：`bindings/README.md`；`bindings/rust/build.rs` L1–37；`bindings/go/zlstack.go` L4–5、`zlstacknet/net.go`（`net.Listener` 实现）；`bindings/python/zlstack.py` L1–40；`bindings/nodejs/{zlstack.js,package.json}`；`wc -l` 实测（Go 586 + 526 + 165、Python 405、Rust 997 + 914）。
- Envoy：`filters/envoy/README.md` L1–25 与 `find filters -type f`（11 文件）。
- CLI：`zlstack-cli/src/command_table.zig`（`COMMANDS` 25 条、`DAEMON_COMMANDS` 44 条）、`main.zig`（USAGE/候选路径/退出码/schema 断言）、`src/shm_stats.zig`、`src/views/common.zig`、`src/views/*.zig`（25 文件，snake_case）、`build.zig`、`src/version.zig`、`src/tests/`；`--output` 写文件使用 `O_NOFOLLOW`（730cfce，拒绝跟随符号链接）；`.github/workflows/ci.yml`；`zlstack/scripts/gate/check_cli_daemon_key_contract.py`（169bb90 等将门禁脚本路径迁到 `scripts/gate/`）。
