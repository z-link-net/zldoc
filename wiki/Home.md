# z-link-net 生态 Wiki 首页

> **文档状态：CURRENT（2026-12-31 源码核查）**
> 本 Wiki 位于 `zldoc/wiki/`，覆盖 **z-link-net 生态的跨项目视角**：分层职责、构建期依赖、
> 跨进程 ABI/IPC/SHM 契约、端到端数据流、统一驱动抽象、双后端门面、门禁与基准、运维入口、
> 配置项接线通路、生态级负面清单与安全边界。
>
> **与子项目 Wiki 的分工**：单个仓库内部的模块细节以各仓 `docs/wiki/` 为权威（见
> [18-文档地图与导航](18-doc-navigation.md)）；本 Wiki 只写「跨越两个及以上子项目」的事实，
> 并对每个结论给出可复核的源码路径。二者冲突时以源码为准，冲突登记在
> [18](18-doc-navigation.md) §4。
>
> **跨仓契约状态索引**以工作区 [`docs/cross-project-alignment.md`](../../docs/cross-project-alignment.md)
> 为唯一权威；本 Wiki 不再保留同名正文。

## 编写与核验约定

- 撰写方式：逐文件读取源码 / `build.zig*` / 脚本 / 配置，**不采信任何既有文档中的架构判断**。
- 所有量化数据（文件数、行数、测试块数、符号数、结构体尺寸、常量值、端口、路径）均由
  文中给出的命令复现；命令基目录为工作区根 `z-link-net/`，除特别说明外在各子项目目录内执行。
- 未实现 / 未接线 / 默认关闭的能力一律**如实标注**，集中登记于
  [16-生态级已知限制与负面清单](16-known-limitations.md)，正文不使用宣传性措辞。
- 页面状态标记遵循 `zlstack/docs/INDEX.md` 的五种约定（`CURRENT` / `TARGET` / `RUNBOOK` / `HISTORICAL` / `⚠️ 内容滞后`），
  定义与校验方式见 [18](18-doc-navigation.md) §3。本 Wiki 自身以 `CURRENT` 与 `RUNBOOK` 两种为主。

## 页面目录

| 编号 | 页面                                                                            | 核心内容                                                                 |
| ---- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| 01   | [生态地图与项目矩阵](01-ecosystem-map.md)                                       | 10 个可构建子项目的职责/规模/成熟度/入口，版本轴与提交基线               |
| 02   | [分层架构与依赖方向](02-architecture-and-dependencies.md)                       | L1/L2/L3 边界、构建期依赖边集、`@import("zlink")` 越界审计               |
| 03   | [跨进程 ABI 契约](03-abi-contract.md)                                           | zlstack-abi 类型布局、魔数命名空间、句柄编码、能力位、防漂移机制         |
| 04   | [控制面：UDS 与管理协议](04-control-plane-ipc.md)                               | IPC 路径与消息类型、管理面协议、fd 传递、能力协商                        |
| 05   | [数据面：共享内存环与零拷贝](05-shared-memory-dataplane.md)                     | SHM 池布局、生命周期控制环、描述符、UMEM 借出、租约                      |
| 06   | [端到端调用时序](06-end-to-end-flows.md)                                        | 启动注册 / listen-accept / 收发 / 关闭 / 观测查询五条主时序              |
| 07   | [驱动层统一抽象](07-backend-drivers.md)                                         | AF_XDP / DPDK / TAP 三后端的编译期单态化引擎契约与能力矩阵               |
| 07b  | [AF_XDP 与 DPDK 对比与选型](07b-backend-selection.md)                           | 两后端的机制/部署前置/能力差异矩阵、双机实测对照、选型决策表             |
| 08   | [zlink 协议引擎集成契约](08-zlink-engine-integration.md)                        | Engine API 调用面、事件映射、内存所有权、配置对齐                        |
| 09   | [zlcore 双后端门面契约](09-zlcore-dual-backend.md)                              | traits 契约、编译期路由、provider 注入、句柄与零拷贝视图语义             |
| 10   | [应用接入：zlwebserver 与 zlquic](10-applications.md)                           | zlwebserver 的 HTTP 接入、zlquic 的 Provider 注入与协议边界              |
| 11   | [接入工具链：SDK 与 CLI](11-sdk-and-cli-toolchain.md)                           | 多语言绑定状态、CLI 命令面与 JSON/退出码契约、stats.bin 跨仓对账         |
| 12   | [压测与验证体系：zlbench](12-zlbench-verification.md)                           | 协议引擎、场景模型、分布式集群、门禁与导出契约                           |
| 13   | [构建系统与测试门禁](13-build-test-gates.md)                                    | 根/子项目构建选项矩阵、测试规模口径、ci_gate 12 阶段                     |
| 14   | [性能基准与解读原则](14-performance-baseline.md)                                | 权威基准数据、Append-Only 记录规范、有效性判据                           |
| 15   | [运维 Runbook 与脚本入口](15-operations-runbook.md)                             | 启停/自愈/诊断/压测脚本、systemd 单元、环境变量矩阵                      |
| 16   | [生态级已知限制与负面清单](16-known-limitations.md)                             | 跨项目汇总的死配置、未接线模块、平台与并发边界                           |
| 17   | [安全边界与信任模型](17-security-boundaries.md)                                 | 暴露面、鉴权现状、密钥与证书真相、契约层安全纪律                         |
| 18   | [文档地图与导航](18-doc-navigation.md)                                          | 各仓 Wiki 页面清单、根 `docs/` 索引、漂移与重复登记                      |
| 19   | [术语表与量化口径](19-glossary.md)                                              | 术语定义、命名约定、统计命令与全生态量化审计表                           |
| 20   | [配置项接线全表](20-configuration-wiring.md)                                    | 四仓配置入口形态、字段流向、只写不读字段名单、运行时调参链的两个断点     |
| 21   | [错误码与故障传播](21-error-semantics.md)                                       | 14 个错误码的真相源、三段传播链、三套词表、数据面为什么只剩 `SendFailed` |
| 22   | [zldns：DNS 应用（DoH/DoT/DoQ）](22-zldns.md)                                   | 双后端查询、加密上游/服务端、缓存、退出码与 ML-DSA 实验边界              |
| 23   | [跨仓 Zig 编写风格恢复残片](../../docs/coding-conventions-recovered-excerpt.md) | 原冻结规范尚未完整找回；残片不能代替完整基线                             |

## 按角色的阅读路径

| 你是……                          | 建议顺序                                                                                                                                                                                                        |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **配了不生效 / 调参没反应**     | [20 配置接线全表](20-configuration-wiring.md) §6（四步定位）→ [15 运维 Runbook](15-operations-runbook.md) §6 → [16 限制清单](16-known-limitations.md) §3                                                        |
| **看不懂返回值 / 退出码**       | [21 错误码三套词表](21-error-semantics.md) §3.5（`-2` ≠ `errno=2`）→ §5 排障速查 → [11](11-sdk-and-cli-toolchain.md) §8.3（CLI 退出码契约）                                                                     |
| **新人 / 建立全局认知**         | [01 生态地图](01-ecosystem-map.md) → [02 分层与依赖](02-architecture-and-dependencies.md) → [06 端到端时序](06-end-to-end-flows.md)                                                                             |
| **要把应用接入 zlstack**        | [09 zlcore 门面](09-zlcore-dual-backend.md) → [03 ABI 契约](03-abi-contract.md) → [04 控制面](04-control-plane-ipc.md) → [05 数据面](05-shared-memory-dataplane.md) → [11 SDK/CLI](11-sdk-and-cli-toolchain.md) |
| **改跨进程契约（ABI/IPC/SHM）** | [03](03-abi-contract.md) → [04](04-control-plane-ipc.md) → [05](05-shared-memory-dataplane.md) → [13 门禁](13-build-test-gates.md)（append-only 纪律与防漂移）                                                  |
| **驱动 / 数据面开发**           | [07 驱动抽象](07-backend-drivers.md) → [07b 后端选型](07b-backend-selection.md) → [08 zlink 集成](08-zlink-engine-integration.md) → [05](05-shared-memory-dataplane.md)                                         |
| **上线 / 值班运维**             | [15 运维 Runbook](15-operations-runbook.md) → [16 限制清单](16-known-limitations.md) → [11 CLI](11-sdk-and-cli-toolchain.md) → [17 安全边界](17-security-boundaries.md)                                         |
| **性能选型 / 容量评估**         | [14 性能基准](14-performance-baseline.md) → [07b 后端选型](07b-backend-selection.md) → [12 压测体系](12-zlbench-verification.md) → [16](16-known-limitations.md)                                                |
| **提交代码前**                  | [13 构建与门禁](13-build-test-gates.md) → [02](02-architecture-and-dependencies.md) §4（边界审计）                                                                                                              |
| **维护文档**                    | [18 文档地图](18-doc-navigation.md) → [19 量化口径](19-glossary.md) → [20 配置接线](20-configuration-wiring.md)                                                                                                 |

## 生态速览（实测数据，2026-12-31）

- **工具链**：`zig version` → `0.16.0`；工作区根 `build.zig.zon` 声明
  `minimum_zig_version = "0.16.0"`、`version = "0.1.0"`、**10 个本地路径依赖**（含 `zldns`）。
- **子项目**：**10 个可独立构建的 Zig 仓库**（zlstack / zlink / zlcore / zlwebserver / zlquic /
  zlstack-abi / zlstack-sdk / zlstack-cli / zlbench / zldns），另有 `zldoc`（文档）与
  `zlchaos`（混沌/故障编排，非 Zig 构建产物，见 [01](01-ecosystem-map.md) §3）。
- **源码规模**：`src/` 合计 **1,011 个 .zig 文件 / 331,170 行**；顶层测试声明
  **3,136 个命名块 + 29 个匿名块 = 3,165 个**（口径：`grep -rh '^test "' src` 与 `^test {`）。
  这是**静态声明数**，不等于 CI 实际执行数；口径与“声明数 ≠ 执行数”的区别见 [19](19-glossary.md) §4。
- **最大依赖扇入**：`zlstack-abi` 被 zlstack / zlcore / zlstack-sdk / zlstack-cli 四仓直接依赖，
  仍是唯一的跨进程契约源；`zlcore` 被 zlwebserver / zlbench / zldns 依赖。
- **生态级门禁**：`zlstack/scripts/gate/ci_gate.sh`（12 阶段 + 4 条可选联网，离线默认，测试数下限
  `CI_GATE_MIN_TESTS=660`）。它是**唯一做跨仓检查**的一份（边界审计 / 配置参考新鲜度 / 文档链接 /
  跨仓键名）；另有 5 份**仓内** `ci_gate.sh`（zlink 那份在 `script/`——**单数**目录），全生态共 **6 份**，
  逐仓步骤数与依赖见 [13](13-build-test-gates.md) §8。2026-12 起 10 个代码仓均有
  `.github/workflows/`（zlstack-abi 为 `abi-ci.yml`），不再存在“无 CI workflow”的仓。

### 2026-12 近期变化（按仓）

| 仓          | 已合入的能力 / 行为变化                                                                                                                                                                                  |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| zlstack     | **Shard-Direct 成为唯一数据面**（`ZLSD` v1 region / IPC 18 / ABI v5 强制；删除 `shard_direct_enabled`/`lent_async_tx` 与 `tx_drain*`）；RX 收敛 pull-only SPSC（删 `rx_handoff`/`runtime_rx_mailbox`）；per-App DRR 与 RX 命令预算；热路径调度参数配置化（`Config` 276 字段）；AF_XDP 批量回收与 SHM 预算 |
| zlwebserver | TLS 发送 WouldBlock 密文滞留/冲刷（`tx_pending`，2026-12-27）；默认后量子混合套件 `mlkem768_x25519`；HTTP/2 流开放寻址索引（2027-01-01）；事件循环时钟缓存；代理鉴权/ACL/缓存/重试/慢启动/粘性会话/主动健康检查/IPv6 上游；H3 会话桥接拆分 |
| zlquic      | **默认引擎 native（纯 Zig）**；native send pacing（`enable_pacing`/`pacing_burst_packets`）、IPv6、未验证连接上限、弱签名证书拒绝；0-RTT/early data 服务端+客户端代码点；hybrid `h3_support` 对齐 H3 扩展/tunnel |
| zlcore      | Shard-Direct 发送（`shard_direct_tx`，含 copy/lent）；per-worker 睡眠槽与 POSIX 嵌套 epoll 补拉；TLS AES-GCM 密钥缓存多路组相联；TLS SNI/client auth/异步 TCP client；TCP_NODELAY level 修复 |
| zlstack-abi | SHM 池布局 **7**（动态子环表+睡眠槽）；新增 `shard_direct_shm`（`ZLSD` v1）与 IPC 18/能力位 35/协商 v5；`MAX_IPC_RECORD_BYTES=4096`；C 探针 `checks=258` |
| zlstack-sdk | `client.zig` 拆分为多模块；HTTP 协议跨语言互操作测试；socket 统计快照；带进度的发送接口                                                                                                                  |
| zlstack-cli | 新增 `sysctl`（list/get/set）、bash/zsh/fish 补全、JSON 结构化错误；视图层拆分                                                                                                                           |
| zlbench     | `agent` 驻留模式与 SSH 分发；服务端采样与产物索引（`server_sample*`/`artifact_index`）；客户端/服务端时序配对（`server_pairing`）；`proc_sample` 重命名与基线管理拆分；控制面访问控制/SSRF 防护/导入鉴权 |
| zldns       | 模块化架构（`forward`/`http1`/`cache`/`encrypted`/`tls_*`/`quic_*`）；`net_util`/`cert_gen` 重命名与 `quic_udp` 拆分；DoQ 流/队列内存预算；TOML 改远程依赖；新增 docs/wiki 三页 |

> 想先跑起来：[15-运维 Runbook](15-operations-runbook.md) §1（唯一脚本入口）→ §3（启停两条路径）→ §4（上线前自检）。
> 想知道「哪些能力其实还不生效」：直接读 [16-生态级已知限制与负面清单](16-known-limitations.md)。
> 想知道「这个结论该以哪份文件为准」：读 [18-文档导航与权威源地图](18-doc-navigation.md) §4。
> 想知道「改了配置为什么不生效」：读 [20-配置项接线全表](20-configuration-wiring.md) §4–§6。
> 想知道「返回 -6 / 退出码 2 / errno=2 分别是什么意思」：读 [21-错误码与故障传播](21-error-semantics.md) §3.5。

## 相关既有文档

- 工作区总览：[../../README.md](../../README.md)
- 跨模块文档索引：[../../docs/INDEX.md](../../docs/INDEX.md)
- 三层架构边界（早期版本）：[../../docs/cross-project-alignment.md](../../docs/cross-project-alignment.md)
- 回归测试指南：[构建与测试门禁](13-build-test-gates.md)
- zlstack 配置字段手册（机器生成，单仓权威）：[../../zlstack/docs/CONFIG_REFERENCE.md](../../zlstack/docs/CONFIG_REFERENCE.md)

## 许可证

Apache License 2.0
