# zldoc — 生态跨项目 Wiki

> 状态：CURRENT（2026-12-11 源码核查）
>
> 本仓库 `wiki/` 目录是 **z-link-net 生态的跨项目 Wiki**：只记录“跨越两个及以上子项目”的事实
> （分层职责、构建依赖、ABI/IPC/SHM 契约、端到端时序、驱动抽象、门禁与基准、运维入口等）。
> 单仓内部细节以各仓 `docs/wiki/` 为权威；二者冲突时以源码为准，漂移登记在
> [18-文档地图与导航](wiki/18-doc-navigation.md) §4。
>
> 架构图：[docs/archify/zldoc-architecture.html](docs/archify/zldoc-architecture.html)

## 项目脚本

各个项目在统一目录下，每个项目有一个子目录，目录名与项目名相同。
大多数脚本在zlstack/scripts/目录下。

## 从哪里开始

| 入口                                                          | 说明                                                    |
| ------------------------------------------------------------- | ------------------------------------------------------- |
| [Home.md](wiki/Home.md)                                       | Wiki 首页：完整页面目录、按角色的阅读路径、生态实测数据 |
| [01-生态地图](wiki/01-ecosystem-map.md)                       | 10 个可构建子项目的职责、规模、成熟度                   |
| [02-分层架构与依赖](wiki/02-architecture-and-dependencies.md) | L1/L2/L3 边界与构建期依赖方向                           |
| [06-端到端调用时序](wiki/06-end-to-end-flows.md)              | 启动注册、listen/accept、收发、关闭、观测查询           |
| [18-文档地图与导航](wiki/18-doc-navigation.md)                | 各仓 Wiki 清单、根 `docs/` 索引、漂移与重复登记         |

## 页面索引

| 编号 | 页面                                                                    | 核心内容                          |
| ---- | ----------------------------------------------------------------------- | --------------------------------- |
| 01   | [生态地图与项目矩阵](wiki/01-ecosystem-map.md)                          | 子项目职责/规模/入口、版本轴      |
| 02   | [分层架构与依赖方向](wiki/02-architecture-and-dependencies.md)          | 分层边界、依赖边集、越界审计      |
| 03   | [跨进程 ABI 契约](wiki/03-abi-contract.md)                              | 类型布局、魔数、句柄编码、能力位  |
| 04   | [控制面：UDS 与管理协议](wiki/04-control-plane-ipc.md)                  | IPC 路径、消息类型、fd 传递       |
| 05   | [数据面：共享内存与零拷贝](wiki/05-shared-memory-dataplane.md)          | SHM 池、控制环、UMEM、租约        |
| 06   | [端到端调用时序](wiki/06-end-to-end-flows.md)                           | 五条主时序                        |
| 07   | [驱动层统一抽象](wiki/07-backend-drivers.md)                            | AF_XDP / DPDK / TAP 契约          |
| 07b  | [后端对比与选型](wiki/07b-backend-selection.md)                         | 机制/部署/能力差异与决策表        |
| 08   | [zlink 协议引擎集成](wiki/08-zlink-engine-integration.md)               | Engine API、事件映射、内存所有权  |
| 09   | [zlcore 双后端门面](wiki/09-zlcore-dual-backend.md)                     | traits、provider 注入、零拷贝语义 |
| 10   | [应用接入](wiki/10-applications.md)                                     | zlwebserver / zlquic 接入方式     |
| 11   | [SDK 与 CLI 工具链](wiki/11-sdk-and-cli-toolchain.md)                   | 多语言绑定、CLI 契约、跨仓对账    |
| 12   | [压测与验证体系](wiki/12-zlbench-verification.md)                       | zlbench 场景、集群、门禁          |
| 13   | [构建系统与测试门禁](wiki/13-build-test-gates.md)                       | 构建矩阵、测试口径、ci_gate       |
| 14   | [性能基准与解读](wiki/14-performance-baseline.md)                       | 权威数据、记录规范、有效性判据    |
| 15   | [运维 Runbook](wiki/15-operations-runbook.md)                           | 启停/自愈/诊断/压测入口           |
| 16   | [已知限制与负面清单](wiki/16-known-limitations.md)                      | 死配置、未接线模块、平台边界      |
| 17   | [安全边界与信任模型](wiki/17-security-boundaries.md)                    | 暴露面、鉴权现状、密钥真相        |
| 18   | [文档地图与导航](wiki/18-doc-navigation.md)                             | 各仓 Wiki、根 docs、漂移登记      |
| 19   | [术语表与量化口径](wiki/19-glossary.md)                                 | 术语、统计命令、量化审计          |
| 20   | [配置项接线全表](wiki/20-configuration-wiring.md)                       | 四仓配置入口与只写不读字段        |
| 21   | [错误码与故障传播](wiki/21-error-semantics.md)                          | 错误码真相源与传播链              |
| 22   | [zldns（DoH/DoT/DoQ）](wiki/22-zldns.md)                                | 查询、加密上游、缓存与退出码      |
| 23   | [跨仓编写风格恢复残片](../docs/coding-conventions-recovered-excerpt.md) | 冻结规范残片，非完整基线          |

## 写作与核验约定

1. **源码为准**：不采信既有文档中的架构判断；量化数据必须给出可复现命令。
2. **状态标记**：页面使用 `CURRENT` / `TARGET` / `RUNBOOK` / `HISTORICAL` / `⚠️ 内容滞后`，
   定义与校验见 [18](wiki/18-doc-navigation.md) §3。
3. **边界**：跨项目事实写在本 Wiki；单仓模块细节放各仓 `docs/wiki/`。
4. **未实现如实标注**：未接线、默认关闭、实验性能力统一登记在
   [16](wiki/16-known-limitations.md)，不使用宣传性措辞。
5. **契约索引**：跨仓契约状态以工作区
   [`docs/cross-project-alignment.md`](../docs/cross-project-alignment.md) 为唯一权威。

## 维护

- 新增/删除页面时，同步更新 [Home.md](wiki/Home.md) 的页面目录与
  [18-文档地图](wiki/18-doc-navigation.md)。
- 提交前运行文档链接检查：

```bash
python3 scripts/check_docs_links.py
```

- 已知限制（负面清单）复核流程：
  - 周期：每月一次，以及方案/发版前随根门禁执行；
  - 命令：`python3 scripts/check_known_limitations.py`（解析 `wiki/16-known-limitations.md` 表格：
    已修复/已澄清条目运行回归断言，未修复条目校验反引号证据路径锚点，失败输出 `STALE` 并非零退出）；
  - 格式：表格行 `| 编号 | 项 | 级别/状态 | 证据 | 影响 |`；已修复项标题用 `~~旧描述~~ **已修复（日期）**`，
    并在 `scripts/check_known_limitations.py` 的 `FIXED_REGRESSIONS` 登记关键 grep 断言；
  - 负责人：生态文档维护者（汇总），各子仓维护者负责修正本仓源码/证据锚点；失效证据须在同一提交更新文档。

- 若与子仓 Wiki 出现冲突，先修源码或文档，再在 [18](wiki/18-doc-navigation.md) §4 登记处理结果。

## 许可证

Apache License 2.0
