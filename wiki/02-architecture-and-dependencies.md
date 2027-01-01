# 02 分层架构与依赖方向

> **文档状态：CURRENT（2026-12-30 源码核查）**
> 本页定义生态的分层职责、**构建期依赖边集**、以及三条由脚本强制执行的边界规则。
> 所有边集取自各仓 `build.zig.zon` 与源码 `@import`，与任何文档的宣传描述无关。

## 1. 分层职责（真实落位）

| 层 | 项目 | 负责 | 明确不负责 | 关键源码 |
|----|------|------|------------|----------|
| L1 应用 | zlwebserver | HTTP/1.1·H2·H3 解析、路由、过滤器、静态/代理（含认证/ACL/代理缓存/主动健康检查/粘性会话/响应级重试/慢启动；TLS 默认启用后量子混合套件，发送 WouldBlock 时密文滞留并冲刷；H2 流开放寻址索引） | 不碰网卡、不实现 TCP 状态机 | [src/pipeline/](../../zlwebserver/src/pipeline)、[src/router/](../../zlwebserver/src/router)、[zlwebserver/docs/wiki/Home.md](../../zlwebserver/docs/wiki/Home.md) |
| L1 协议库 | zlquic | QUIC/H3 协议库（**默认纯 Zig native，hybrid 可选 ngtcp2**；native 支持 pacing、IPv6、H3 扩展/tunnel；ngtcp2 引擎对齐 H3 扩展），**只定义 provider 接口，被 zlcore 引用** | 不实现任何加密原语；不依赖 zlcore | [src/crypto_provider.zig](../../zlquic/src/crypto_provider.zig)、[src/engine/native/h3_tunnel.zig](../../zlquic/src/engine/native/h3_tunnel.zig) |
| L1 应用 | zldns | DNS 查询/加密服务端（DoH/DoT/DoQ），双后端经 zlcore；DoQ 具备流/队列内存预算；模块采用 `net_util`/`cert_gen`/`quic_udp` | 不实现网络栈或 TLS 原语 | [zldns/src/](../../zldns/src/)、[zldns/docs/wiki/01-architecture.md](../../zldns/docs/wiki/01-architecture.md) |
| L1 验证 | zlbench | 多协议压测、场景模型、分布式打流、报表与门禁 API | 不进入产品运行时 | [src/engine/](../../zlbench/src/engine) |
| 门面 | zlcore | traits 抽象 + POSIX/zlstack 双后端 + TLS/QUIC provider 实现注入 | **禁止** `@import("zlink")` | [src/traits/](../../zlcore/src/traits)、[src/backends/](../../zlcore/src/backends) |
| 接入 | zlstack-sdk | C ABI 之上的多语言绑定与租约/poller 封装 | 不重复定义 ABI 类型 | [src/lib.zig](../../zlstack-sdk/src/lib.zig) |
| 运维 | zlstack-cli | 读 daemon 管理面/SHM 快照并渲染 | 只读，不改变数据面状态（除显式命令） | [src/main.zig](../../zlstack-cli/src/main.zig) |
| 契约 | zlstack-abi | 跨进程类型布局、魔数、IPC/SHM/管理协议、C ABI 符号清单 | 不含任何实现逻辑 | [src/lib.zig](../../zlstack-abi/src/lib.zig) |
| L2 运行时 | zlstack | 守护进程、Worker/Shard 调度、App 生命周期、观测导出 | 不实现协议逻辑（委托 zlink） | [src/runtime/](../../zlstack/src/runtime)、[src/ipc/](../../zlstack/src/ipc) |
| L3 协议 | zlink | L2/L3/L4 状态机、会话表、内存池、定时器、拥塞控制 | **不持有 I/O 资源、无内置事件循环** | [src/lib.zig](../../zlink/src/lib.zig) 头部设计原则 |
| L4 驱动 | zlstack/src/backend | AF_XDP / DPDK / TAP 收发与描述符所有权 | 不理解协议语义 | [src/backend/](../../zlstack/src/backend) |

## 2. 构建期依赖边集（取自 `build.zig.zon`）

| 源仓 | 目标 | 声明方式 | 实际用途（源码核实） |
|------|------|----------|----------------------|
| zlstack | zlink | `.path = "../zlink"` | `@import("zlink")` 共 **96 个文件**（含 `src/tests`；分布见 §3.2） |
| zlstack | zlstack-abi | `.path = "../zlstack-abi"` | `@import("zlstack_abi")` 共 70 个文件 |
| zlstack | toml | `https://github.com/sam701/zig-toml`（`zig-0.16` 分支 `8685923`） | TOML 配置解析（远程 tar 包锁定） |
| zlcore | zlstack-abi | `.path = "../zlstack-abi"` | 契约类型 + C ABI 元数据 |
| zlcore | zlquic | `.path = "../zlquic"` | 实现并**注入** zlquic 定义的 provider 接口 |
| zlwebserver | zlcore | `.path = "../zlcore"` | 唯一的网络 API 入口；2026-12 起不再直接依赖 `zlquic`/`zlstack` |
| zlstack-sdk | zlstack-abi | `.path = "../zlstack-abi"` | 类型重导出 |
| zlstack-sdk | zlcore | `.path = "../zlcore"` | 门面复用 |
| zlstack-cli | zlstack-abi | `.path = "../zlstack-abi"` | 管理协议头共享（`mgmt_proto`） |
| zlbench | zlcore | `.path = "../zlcore"` | 后端接入压测 |
| zlbench | zlquic | `.path = "../zlquic"` | H3 客户端引擎 |
| zldns | zlcore | `.path = "../zlcore"` | 双后端与 DNS 状态机、TLS/QUIC 类型 |
| zlink / zlquic / zlstack-abi | —（无依赖） | — | 三仓可独立构建；zlink 仅依赖 `std`，zlquic 默认不链 C 库 |

依赖方向图（**箭头 = 依赖，无环**）：

```text
zlwebserver ──▶ zlcore ──▶ zlquic
                   └────▶ zlstack-abi
zlstack ──▶ zlink
        └──▶ zlstack-abi
zlstack-sdk ──▶ zlcore / zlstack-abi
zlstack-cli ──▶ zlstack-abi
zlbench ──▶ zlcore / zlquic
zldns ──▶ zlcore
```

> `zlcore` 与 `zlstack` **没有构建期依赖**：`zlcore` 的 `build.zig.zon` 只有 `zlstack-abi` 与 `zlquic`；
> 运行期经 C ABI / IPC 交互，见 §4。

> 复现：`for d in zlstack zlink zlcore zlwebserver zlquic zlstack-abi zlstack-sdk zlstack-cli zlbench zldns; do echo "== $d"; sed -n '/dependencies/,/^    }/p' $d/build.zig.zon | grep -E '\.path'; done`

## 3. 三条被脚本强制执行的边界

### 3.1 根工作区选项必须真正下传（fail-closed）

[build.zig](../../build.zig) 只把根选项转发给**真正消费它的三个仓**
（`zlstack` 收 `backend`、`zlwebserver` 收 `enable-zlstack`/`http3`、`zlstack-cli` 收 target/optimize），
其余 7 仓只收 `target`/`optimize`。`test-build-options` 用两仓的
`build_options_witness` 模块断言「根选项确实抵达子模块」：

```bash
zig build test-build-options                      # 通过
zig build test-build-options -Dstack-backend=invalid   # 必须非零退出
```

证据：[build.zig](../../build.zig) L54–62、L83–100；见证模块
[zlstack/src/build_options_witness.zig](../../zlstack/src/build_options_witness.zig)、
[zlwebserver/src/build_options_witness.zig](../../zlwebserver/src/build_options_witness.zig)。

### 3.2 zlstack 内部：谁可以 `@import("zlink")`

规则原文（zlstack/AGENTS.md（`zlstack/AGENTS.md` 当前工作树缺失） L147）：
「应用层/控制层/ABI 层不得直接 `@import("zlink")`（仅允许 adapter、backend 包类型与 runtime 协议 owner 引用）；
越界由 `scripts/gate/audit_app_ipc_deps.sh` fail-closed 审计」。

实测当前 `@import("zlink")` 的文件分布（`grep -rl '@import("zlink")' zlstack/src`）：

| 目录 | 文件数 | 是否在放行白名单 |
|------|--------|------------------|
| `src/runtime` | 56 | ✅ 在 `ALLOWED_ZLINK_DIRS` |
| `src/tests` | 18 | ✅ 在 `ALLOWED_ZLINK_PATHS` |
| `src/backend` | 12 | ✅ 放行 |
| `src/io` | 4 | ✅ 放行 |
| `src/core` | 3 | ✅ 放行 |
| `src/config.zig` | 1 | ✅ 放行（引用引擎 `OooMode` 枚举） |
| `src/adapter` | 1 | ✅ 放行 |

白名单原文（[audit_app_ipc_deps.sh](../../zlstack/scripts/gate/audit_app_ipc_deps.sh) L54–71）：

- `ALLOWED_ZLINK_DIRS = src/adapter src/backend src/runtime src/io src/core src/dispatch src/observability`
- `ALLOWED_ZLINK_PATHS = build.zig src/tests test src/config.zig`
- 表内白名单**有效期截止 2026-12-31**，到期强制 fail-closed 推动重构（脚本 L110–120 注释）。
- 该审计是 ci_gate 第 6 阶段（`6/12 zlstack/zlink boundary audit`，`--strict` 下违反即非零退出）。

> ⚠️ 事实澄清：早期审计文档（已删除）A.1 认为
> 「该约束在当前代码中不成立」，理由是 `backend`/`runtime`/`core`/`io` 都在直接 import zlink。
> 但脚本白名单本身**就把这些目录列为合法**（并写明是迁移期放行 + 到期失效），
> 因此「违规」与「脚本判定」不是同一回事。维护时以脚本裁决为准。

### 3.3 zlcore 严禁反向依赖 zlink

- 规则：[zlcore/scripts/ci_gate.sh](../../zlcore/scripts/ci_gate.sh) Step 2/5 静态审计，发现真实 import 即失败。
- 实现细节：审计会剔除注释行（`grep -vE ':[0-9]+:[[:space:]]*(//|/\*)'`），
  因为源码里有说明性注释提到该禁令（唯一命中是
  [zlcore/src/protocols/udp.zig](../../zlcore/src/protocols/udp.zig) L14 的注释）。
- 当前状态：**0 处真实 import**，边界成立。

## 4. 运行期进程边界（与构建依赖正交）

| 进程 | 形态 | 与其它进程的接口 |
|------|------|------------------|
| `zlstackd` | 常驻守护进程 | App IPC UDS（默认 `/var/run/zlstack.sock`）+ 管理 UDS（`/var/run/zlstack-mgmt.sock`）+ App SHM 池（v7）+ Shard-Direct 独立 region（`ZLSD` v1） |
| App 进程（zlwebserver / SDK 应用 / zlbench） | 多进程，每进程可绑独立 CPU | 经 zlcore（或 SDK）走同一契约；注册 `requested_abi_version=5` 并 attach Shard-Direct region |
| `zlstack-cli` / `zlstat-bin` | 短生命周期观测进程 | 管理 UDS + `/var/run/zlstack/` 导出文件 + `/dev/shm/zlstack_stats` |

进程间**数据面**唯一路径是共享内存：App SHM 池的 RX 子环/控制环（daemon→App 事件与生命周期）
+ Shard-Direct region 的 per-(worker, shard) `app_tx_submit` lane（App→daemon TX，配合
`wake_seq` futex 唤醒）；**控制面**唯一通道是 UDS。旧 UDS TX 排空与旧池 TX 环生产路径已移除。
路径与消息格式见 [04-控制面：UDS 与管理协议](04-control-plane-ipc.md)、
[05-数据面：共享内存环与零拷贝](05-shared-memory-dataplane.md)。

## 5. 反向依赖禁止清单（选型/评审用）

| 禁止项 | 原因 | 现状 |
|--------|------|------|
| zlink 依赖任何其它子项目 | 引擎必须可独立测试与复用 | 成立（`build.zig.zon` 无依赖） |
| zlcore `@import("zlink")` | 基座层不得反向依赖引擎 | 成立，有门禁 |
| 应用层直接 `@import("zlstack")` 模块 | 应用只应面向 zlcore 门面 | 成立（zlwebserver 已无 `@import`/`linkLibrary` 边） |
| zlstack-abi 含实现逻辑 | 契约层必须语言无关、可冻结 | 成立（32 个源文件，含 `shard_direct_shm.zig`，全为布局/常量/纯函数 + 自测） |
| 数据面使用 `std.Io` 异步原语 | AF_XDP/XSK/SPSC/per-core 路径禁 Future；仅控制面可用 | 由 `audit_app_ipc_deps.sh` fail-closed 固化（AGENTS.md L143、脚本 L190） |

## 相关页面

- 契约细节：[03-跨进程 ABI 契约](03-abi-contract.md)
- 门面与 provider 注入：[09-zlcore 双后端门面契约](09-zlcore-dual-backend.md)
- 门禁阶段全表：[13-构建系统与测试门禁](13-build-test-gates.md)

## 编写依据

- `build.zig.zon` 的 `.dependencies` 字段（2026-10-31 逐仓读取）。
- `@import` 分布：`grep -rl` 实测（文件数口径，非出现次数口径）。
- 边界规则：`zlstack/AGENTS.md` L143/L147、`zlstack/scripts/gate/audit_app_ipc_deps.sh` L50–120/L190、
  `zlcore/scripts/ci_gate.sh` Step 2、根 `build.zig` L15–100。
