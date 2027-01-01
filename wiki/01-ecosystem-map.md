# 01 生态地图与项目矩阵

> **文档状态：CURRENT（2026-12-31 源码核查）**
> 本页给出 10 个可构建子项目的职责边界、实测规模、产物名称、依赖边与版本轴。
> 规模口径与复现命令见 [19-术语表与量化口径](19-glossary.md) §3；分层规则见
> [02-分层架构与依赖方向](02-architecture-and-dependencies.md)。

## 1. 项目矩阵（实测）

| 项目 | 层 | 语言 | `src/` 规模¹ | 主要产物 | 直接依赖（build.zig.zon） | 自有 Wiki |
|------|----|------|-------------|----------|---------------------------|-----------|
| [zlstack](../../zlstack/) | 运行时 + 驱动 | Zig | 369 文件 / 109,105 行 / 946 命名 + 5 匿名测试声明 | `zlstackd`、`zlstack`(lib)、`zlstat-bin`、`dpdk_connectivity_check` + 可选 bench/probe | `zlink`、`zlstack-abi`、`zig-toml`（远程） | [docs/wiki/Home.md](../../zlstack/docs/wiki/Home.md)（22 页） |
| [zlink](../../zlink/) | 协议引擎 | Zig | 94 / 35,239 / 323 | `zlink`(lib)、`zlink-demo`、`benchmark_tcp`/`benchmark_udp` 等 bench、`zlink-fuzz-asan` | 无（仅 `std`） | [docs/wiki/Home.md](../../zlink/docs/wiki/Home.md)（23 页） |
| [zlcore](../../zlcore/) | 门面 / 抽象 | Zig | 99 / 33,774 / 285 | `zlcore`(lib) | `zlstack-abi`、`zlquic` | [docs/wiki/index.md](../../zlcore/docs/wiki/index.md)（19 页） |
| [zlwebserver](../../zlwebserver/) | 应用 | Zig | 160 / 54,401 / 580 | `zlwebserver` | `zlcore`（2026-12 起不再直接依赖/链接 `zlstack`、`zlquic`） | [docs/wiki/Home.md](../../zlwebserver/docs/wiki/Home.md)（27 页） |
| [zlquic](../../zlquic/) | 协议库（被 zlcore 引用） | Zig（hybrid 可选 ngtcp2） | 59 / 32,877 / 314 | `zlquic`(lib) | 默认 native 无 Zig 依赖；`-Dengine=hybrid` 链接 ngtcp2 | [docs/wiki/00-Home.md](../../zlquic/docs/wiki/00-Home.md)（18 页） |
| [zlstack-abi](../../zlstack-abi/) | 契约 | Zig / C ABI | 32 / 8,854 / 169 | `zlstack_abi`(lib)、`abi_layout_oracle`、`c_abi_metadata_probe`、`drift_check_probe` | 无 | [docs/wiki/Home.md](../../zlstack-abi/docs/wiki/Home.md)（15 页） |
| [zlstack-sdk](../../zlstack-sdk/) | 接入 | Zig / C / Go / Rust / Python / Node.js | 21 / 3,615 / 41 | `zlstack_sdk`(lib)、`echo_server`、`sdk_c_provider_probe`、`c_abi_smoke`、`c_link_smoke`、`tcp_server_example` | `zlstack-abi`、`zlcore` | [docs/wiki/Home.md](../../zlstack-sdk/docs/wiki/Home.md)（16 页） |
| [zlstack-cli](../../zlstack-cli/) | 运维 | Zig | 47 / 14,805 / 178 | `zlstack-cli` | `zlstack-abi` | [docs/wiki/Home.md](../../zlstack-cli/docs/wiki/Home.md)（17 页） |
| [zlbench](../../zlbench/) | 验证 | Zig（hybrid H3 可选 ngtcp2） | 110 / 35,128 / 272 | `zlbench` | `zlcore`、`zlquic` | [docs/wiki/Home.md](../../zlbench/docs/wiki/Home.md)（24 页） |
| [zldns](../../zldns/) | 应用 / DNS | Zig | 20 / 3,372 / 28 | `zldns` | `zlcore`（另需 `zlquic`/`zlstack-abi`/`zlstack` 同工作区） | [docs/wiki/01-architecture.md](../../zldns/docs/wiki/01-architecture.md)（3 页） |

¹ 口径：`find src -name '*.zig'`；`cat` 行数；测试声明为 `grep -rh '^test "' src` 与 `grep -rh '^test {' src` 之和。
均为**静态计数**，不等于 `zig build test` 实际执行数（后者受条件编译与模块图裁剪影响，见 [13](13-build-test-gates.md) §3）。
合计 **1,011 个 .zig / 331,170 行 / 3,165 个测试声明**（3,136 命名 + 29 匿名，2026-12-31 实测），与 [Home](Home.md) 生态速览同口径。
上一版（2026-10-31）的 651 / 214,360 / 1,868 已不再适用，差异主要来自模块拆分与新增测试。

## 2. 分层视图（源码核实后的真实拓扑）

```text
┌── L1 应用层 ─────────────────────────────────────────────────────┐
│ zlwebserver (HTTP/1.1·H2·H3)   zlquic (协议库，被 zlcore 引用)     │
│ zlbench   (压测/门禁)           Custom Apps (经 zlstack-sdk 接入)  │
└──────────────┬───────────────────────────────────────────────────┘
               │ 统一经 zlcore.impl.socket 门面（编译期二选一路由）
┌── 门面 / 接入层 ─────────────────────────────────────────────────┐
│ zlcore (traits + POSIX/zlstack 双后端 + TLS/QUIC providers)        │
│ zlstack-sdk (C/Go/Rust/Python/Node.js 绑定)  zlstack-cli (运维)     │
└──────────────┬───────────────────────────────────────────────────┘
               │ 跨进程契约（唯一真相源）
┌── 契约层 ──────┴────────────────────────────────────────────────┐
│ zlstack-abi：C ABI 符号 / Handle / Event / Config / IPC / SHM 布局   │
└──────────────┬───────────────────────────────────────────────────┘
               │ daemon 侧实现
┌── 运行时 + 协议 + 驱动层 ────────────────────────────────────────┐
│ zlstack/zlstackd  ──@import("zlink")──▶  zlink (L2/L3/L4 引擎)     │
│        │                                                        │
│        └─▶ 后端：AF_XDP (31 文件) / DPDK (14 文件) / TAP          │
└──────────────────────────────────────────────────────────────────┘
```

与早期文档的差异（**以源码为准**）：[../../docs/cross-project-alignment.md](../../docs/cross-project-alignment.md)
把拓扑描述为「zlwebserver → zlstack → zlink」三级直连，但当前代码链路是：

1. zlwebserver 的业务 I/O **全部经 zlcore 门面**，在编译期二选一：
   `impl.socket = if (build_options.enable_zlstack) backends/zlstack/socket.zig else impl/posix/socket.zig`
   （[zlcore/src/lib.zig](../../zlcore/src/lib.zig)）。
2. zlwebserver 源码中 **没有任何 `@import("zlstack")` 模块引用，也没有任何 `extern fn` 声明**；
   2026-12 起其 `build.zig.zon` 与 `build.zig` 也**不再直接依赖或链接 `zlstack`/`zlquic`**，
   只依赖 `zlcore` 一个本地路径依赖（QUIC/zlstack 类型由 zlcore 单向拉入，避免同一编译图重复实例化）。
   即：**zlstack 对 zlwebserver 不再是构建期链接边**；运行期收发由 zlcore 的纯 Zig ABI 实现完成。
3. zlcore 的 zlstack 后端**不依赖 libzlstack 符号**：`extern fn zl_*` 只存在于已废弃且默认关闭的
   `direct_socket.zig`（15 处，受 `-Denable_deprecated_direct` 门控，
   [zlcore/build.zig](../../zlcore/build.zig) L21–29、[zlcore/src/lib.zig](../../zlcore/src/lib.zig)）。

详见 [09-zlcore 双后端门面契约](09-zlcore-dual-backend.md)。

## 3. 非产品目录

| 目录 | 性质 | 说明 |
|------|------|------|
| [zldoc/](../) | 文档 | 本 Wiki 所在地；另有 2026-10-07 架构审计与早期方法论/回归文档 |
| [docs/](../../docs/) | 文档 | 工作区根跨模块文档索引（[INDEX.md](../../docs/INDEX.md)） |
| `zlbench_head/`（已移除） | 参照副本 | 历史参照副本，已从工作区移除，不纳入规模统计与依赖图 |
| [zlchaos/](../../zlchaos/) | 混沌/故障编排 | 场景、拓扑与校验脚本集合，不是 Zig 构建产物，也不进入根 `build.zig` 编排 |
| `zig-pkg/toml-0.3.0-*` | 第三方包 | TOML 解析器（`zlstack` / `zldns` 通过 `build.zig.zon` 锁定远程 tarball 哈希） |
| `zlstack/zlink`、`zlstack/zlcore` … | 符号链接 | zlstack 仓库内为方便跨仓阅读建立的链接，不是独立项目 |

> 复现：`ls -l zlstack/ | grep '\->'`。

## 4. 版本轴（多套并存，勿混淆）

| 轴 | 取值 | 证据 |
|----|------|------|
| 工作区根 | `0.1.0`，`minimum_zig_version = "0.16.0"`，`fingerprint = 0x74b9b42db39b61c2` | [build.zig.zon](../../build.zig.zon) |
| 各仓 build.zig.zon | zlstack / zlink / zlcore / zlwebserver / zlquic / zlstack-abi / zldns = `0.1.0`；zlstack-sdk / zlstack-cli = `0.2.0`；zlbench = `0.5.0` | 各仓 `build.zig.zon` 的 `.version` 字段 |
| ABI 语义版本 | `0.1.0`（`metadata.version`），能力位 `FROZEN_CAPABILITIES = ZERO_COPY` | [zlstack-abi/src/metadata.zig](../../zlstack-abi/src/metadata.zig) |
| ABI 布局/协商版本 | SHM 控制环 `SHM_ABI_VERSION_1 = 1` / `SHM_ABI_VERSION_2 = 2`；SHM 池 `POOL_LAYOUT_VERSION = 7`（动态子环表 + 睡眠槽拆行） + `layout_hash`；Shard-Direct region `shard_direct_layout_version = 1`；注册协商 `requested_abi_version = 5`（Shard-Direct 必需） | [shm_control.zig](../../zlstack-abi/src/shm_control.zig)、[shm_pool_types.zig](../../zlstack-abi/src/shm_pool_types.zig)、[shard_direct_shm.zig](../../zlstack-abi/src/shard_direct_shm.zig)、[ipc.zig](../../zlstack-abi/src/ipc.zig) |
| 管理协议版本 | `MGMT_VERSION = 1` | [mgmt_proto.zig](../../zlstack-abi/src/mgmt_proto.zig) |
| CLI 输出契约 | JSON `schema = "zlstack.cli/v1"`；`VERSION = "0.2.0"`（与 zon 同步） | [zlstack-cli/src/main.zig](../../zlstack-cli/src/main.zig)、[version.zig](../../zlstack-cli/src/version.zig) |
| zlbench 显示版本 | 默认 `0.5.0`，可 `-Dversion=` 覆盖；`-Dgit-sha=` 覆盖内嵌 sha | [zlbench/build.zig](../../zlbench/build.zig) |

> 结论：**不存在单一「生态版本号」**。跨仓排查时必须同时核对（a）各仓 zon 版本、
> （b）ABI 协商版本、（c）`layout_hash`。三者任一不一致都可能表现为「能连上但数据错」。

## 5. 成熟度（按源码证据定性，不用宣传口径）

| 项目 / 能力 | 定性 | 证据 |
|-------------|------|------|
| zlstack + AF_XDP 主路径 | 主路径，有双机基准记录（Linux only） | [zlstack/src/backend/af_xdp/](../../zlstack/src/backend/af_xdp)（31 个 .zig 文件）；基准记录见 [14](14-performance-baseline.md) |
| zlstack + DPDK | **实验性**：原生 PMD 已实测，但 `BackendOps` 能力面窄于 AF_XDP | [zlstack/docs/wiki/14-testing-and-limitations.md](../../zlstack/docs/wiki/14-testing-and-limitations.md) §5；编译门禁 `scripts/gate/check_dpdk_compile.sh` |
| zlstack + TAP | 功能可用（开发/联调主路径），根构建默认 `-Dstack-backend=tap` | [build.zig](../../build.zig) 的 `stack_backend` 默认值 |
| zlink TCP/UDP/IP | 可用；边界项集中在 DoS 阈值可调性与部分协议选项 | [zlink/docs/wiki/12-limitations-roadmap.md](../../zlink/docs/wiki/12-limitations-roadmap.md) §1 |
| zlcore POSIX 后端 | 可用（默认 `-Dbackend=posix`） | [zlcore/build.zig](../../zlcore/build.zig) |
| zlquic `native`（纯 Zig） | **默认引擎**；QUIC v1；不支持 DATAGRAM / QUIC v2；0-RTT/early data 已实现（服务端 native+hybrid，客户端 native 内置） | [zlquic/build.zig](../../zlquic/build.zig)、[zlquic/docs/wiki/14-Protocol-Compliance.md](../../zlquic/docs/wiki/14-Protocol-Compliance.md) |
| zlquic `hybrid`（ngtcp2） | 可选回退：`-Dengine=hybrid` 才链接 ngtcp2 | [zlquic/build.zig](../../zlquic/build.zig) |
| zldns 查询 / 加密服务端 | 可用（POSIX + zlstack 双后端；DoH/DoT/DoQ）；ML-DSA 为实验互通 | [zldns/README.md](../../zldns/README.md) |
| 网卡 Inline TLS 卸载 | 契约已定义（`set_tls_crypto` / `tls_offload.zig`），daemon 侧未接线 | [zlstack-abi/src/tls_offload.zig](../../zlstack-abi/src/tls_offload.zig)；[zlstack/docs/wiki/14](../../zlstack/docs/wiki/14-testing-and-limitations.md) §5 |
| SDK 的 Rust(tokio) crate 与 Envoy filter | 原型：存在于 `bindings/rust/`、`filters/envoy/`，不由 Zig 构建系统编译，故不在 `zig build test-all` 覆盖范围内（Zig 侧 `zlstack-sdk` 本身在覆盖内） | [zlstack-sdk/bindings/rust/](../../zlstack-sdk/bindings/rust)、[zlstack-sdk/filters/](../../zlstack-sdk/filters) |
| zlbench HTTP/3 与 transaction 场景 | H3 实验性、事务链原型 | [zlbench/docs/wiki/12-known-limitations.md](../../zlbench/docs/wiki/12-known-limitations.md) §1、§2 |

## 6. 提交基线（2026-12-31 读取）

各子项目是**独立 git 仓库**；以各子仓自己的 HEAD 为准（不要用工作区根的聚合历史代替）。

| 仓库 | HEAD | 日期 |
|------|------|------|
| zlstack | `adc5676` | 2027-01-01 |
| zlink | `0c7e4a6` | 2027-01-01 |
| zlcore | `0b2dade` | 2026-12-31 |
| zlwebserver | `19eaa66` | 2027-01-01 |
| zlquic | `1fe8e2a` | 2026-12-21 |
| zlstack-abi | `567d9bb` | 2026-12-30 |
| zlstack-sdk | `3552e13` | 2026-12-21 |
| zlstack-cli | `e7e418d` | 2026-12-20 |
| zlbench | `ea2fec1` | 2026-12-30 |
| zldns | `19c38ba` | 2026-12-21 |
| zlchaos | `00cc676` | 2026-12-13 |

> 复现：`for d in zlstack zlink zlcore zlwebserver zlquic zlstack-abi zlstack-sdk zlstack-cli zlbench zldns zlchaos; do git -C $d log -1 --format='%h %ad %s' --date=short; done`

## 相关页面

- 依赖边集与越界审计：[02-分层架构与依赖方向](02-architecture-and-dependencies.md)
- 各仓文档清单与状态：[18-文档地图与导航](18-doc-navigation.md)
- 全生态量化审计与漂移登记：[19-术语表与量化口径](19-glossary.md) §3–§4

## 编写依据

- 规模统计：对各仓 `src/` 的 `find` / `wc` / `grep` 实测（2026-12-31）。
- 依赖边：各仓 `build.zig.zon` 的 `.dependencies.*.path` 字段。
- 产物名：各仓 `build.zig` 中 `addExecutable` / `addLibrary` 的 `.name` 字段。
- 版本轴：各仓 `build.zig.zon` 与 ABI/CLI 源码常量。
- 成熟度：各仓限制页 + 源码分支证据（未采信 README 的成熟度表述）。
