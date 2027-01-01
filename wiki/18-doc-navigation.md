# 18 文档导航与权威源地图

> **文档状态：CURRENT（2026-12-31 核查）**
> 这个生态有 **230 份 `docs/` 下的 Markdown**（10 个 Zig 仓 + `zlchaos` + 根 `docs/`）、
> 十一个代码目录、三种文档层级。
> 最容易浪费时间的不是"没有文档"，而是**读了一份过期文档却以为它是权威的**。本页只回答一个问题：**某个结论该以哪份文件为准。**

## 1. 三层文档体系

| 层 | 位置 | 管辖范围 | 不该从这里取什么 |
|----|------|----------|------------------|
| **生态层** | [`zldoc/wiki/`](Home.md)（本页所在，24 页） | 跨越 **≥2 个子项目**的事实：ABI 契约、分层禁令、跨仓调用链、跨仓门禁与口径 | 单仓内部实现细节（各仓 wiki 更细、更新更快） |
| **规范层** | [`docs/`](../../docs/INDEX.md)（根，9 份） | 跨项目**架构规范与阶段方案**（P0/P1/P2）、回归指南 | 任何具体数值（性能数字一律回 zlstack） |
| **仓内层** | `<repo>/docs/`（10 个 Zig 仓 + `zlchaos`，共 230 份） | 该仓的架构/配置/运维/限制 | 跨仓结论（仓内视角看不到另一半链路） |

## 2. 各仓文档规模与入口（注意入口文件名不统一）

| 仓 | `docs/` 总 MD | 其中 `docs/wiki/` | wiki 入口 | 权威索引 |
|----|--------------|-------------------|-----------|----------|
| zlstack | 30 | 22 | `Home.md` | ✅ `zlstack/docs/INDEX.md` |
| zlwebserver | 42 | 27 | `Home.md` + `_Sidebar.md` | ❌ 无 INDEX |
| zlcore | 19 | 19 | **`index.md`**（小写、非 Home） | ❌ |
| zlink | 24 | 23 | `Home.md` | ❌ |
| zlbench | 25 | 24 | `Home.md` | ❌ |
| zlstack-abi | 24 | 15 | `Home.md` | ❌ |
| zlstack-cli | 18 | 17 | `Home.md` + `_Sidebar.md` | ❌ |
| zlstack-sdk | 18 | 16 | `Home.md` | ❌ |
| zlquic | 17 | 17 | **`00-Home.md`** + `_Sidebar.md` + `_Footer.md` | ❌ |
| zldns | 0 | 0 | 无 `docs/`，只有 `README.md` | ❌ |
| zlchaos | 2 | 0 | `docs/chaos-project-design.md` 等 | ❌ |

```bash
for d in zlstack zlwebserver zlcore zlink zlbench zlstack-abi zlstack-cli zlstack-sdk zlquic zldns zlchaos; do
  printf "%-12s docs=%-3s wiki=%-3s entry=%s\n" "$d" \
    "$(find $d/docs -name '*.md' 2>/dev/null | wc -l)" \
    "$(find $d/docs/wiki -name '*.md' 2>/dev/null | wc -l)" \
    "$(ls $d/docs/wiki 2>/dev/null | grep -iE '^(home|index|00-)' | tr '\n' ',')"
done
```

> 写工具/脚本要遍历各仓 wiki 时，**不能假设入口是 `Home.md`**：zlcore 是 `index.md`、zlquic 是 `00-Home.md`。

## 3. 状态标记体系（只有 zlstack 定义全了）

`zlstack/docs/INDEX.md` L5–10 是整个生态事实上的标记规范，其他仓没有对应定义：

| 标记 | 定义（原文） |
|------|-------------|
| `CURRENT` | 与代码一致的当前权威描述 |
| `TARGET` | 既定架构方向/实施方案，**改动前必读**（≠ 已实现） |
| `RUNBOOK` | 可执行的运维/调试/压测 SOP |
| `HISTORICAL` | 只读历史/过程记录，不再演进 |
| `⚠️` | 内容滞后，**需同步更新后才可视为权威** |

**语言约定**（同文件 L12，很重要但常被忽略）：

> 中文文档为权威版本；英文文档（当前仅 `JOINT_TEST_RUNBOOK_en.md`）是参考译文，可能滞后于中文版，两者冲突时以中文版为准。
> 新增文档默认只写中文，避免双语维护成本。

校验入口：`python3 zlstack/scripts/gate/check_doc_links.py --status`——检查相对链接可达性，并报告**缺状态标记**的文档
（`README.md`/`INDEX.md` 豁免）。规则里还有两条常被踩的：目标以 `/` 结尾必须解析为目录；代码块内的链接不计。

## 4. 结论 → 权威源对照表（本页的核心用途）

| 你要确认的结论 | 唯一权威源 | 常见误读源 |
|----------------|-----------|-----------|
| 跨进程结构体尺寸/偏移 | `zlstack-abi/src/*.zig` 的 `extern struct` + comptime 断言（[03](03-abi-contract.md)） | 任何文档里的字节数表格，包括 `docs/p0-*.md` |
| IPC 命令码与语义 | `zlstack-abi/src/ipc.zig` 枚举 + `zlstack/src/ipc/` daemon 实现 | SDK 侧注释（SDK 是消费方，可能领先或滞后） |
| 性能数字 | `zlstack/docs/wiki/12-performance.md`（现存摘要；历史 `zlstack/docs/dual-host-benchmark.md` 当前工作树缺失，仅 git 历史可查） | `docs/pressure_testing_methodology.md` |
| 门禁阈值/回归判据 | `zlstack/scripts/baseline.json` + `benchmark_gate_lib.sh`（代码为准） | 脚本**头部注释**（`test_rate_1000.sh` 注释与代码不一致，[16](16-known-limitations.md) §5） |
| 部署参数（capability/路径/绑定） | `zlstack/scripts/*.service.example` + `zlstack/src/config.zig` | `zlstack.toml`（部分键缺失，靠 env；且三处 offload 注释与值矛盾） |
| 脚本清单与用途 | `zlstack/scripts/README.md`（`zlstack.sh list --check` 校验一致性） | 直接 `ls zlstack/scripts/`（2026-12-31 为 19 项，脚本已收敛到 `scripts/gate/` 等子目录；以 README 为准） |
| 跨进程错误码与返回值语义 | `zlstack-abi/src/error.zig`（值）+ `include/zstack_abi.h` L95–108（C 宏）+ L703–712（6 条调用方策略）；下游解码见 [21](21-error-semantics.md) | ⚠️ `zlstack-abi/zig-out/include/zstack_abi.h`（构建产物旧副本，只有 7 个错误宏）；把负值当 errno 用（CLI 文案面向 POSIX errno，[21](21-error-semantics.md) §3.5） |
| 配置项默认值 | `zlstack/src/config_types.zig` 结构体字段默认（生成物 `CONFIG_REFERENCE.md` 受 `--check` 门禁） | `zlstack.toml` 的注释文本 |
| 配置项**改了会不会生效** | 该字段在 `zlstack/src/{runtime,backend,ipc,observability}` 里是否有消费点（逐字段 grep，[20](20-configuration-wiring.md) §3、§5） | `zlstack.toml` 里有这个键（已有 7 个字段只写不读，[16](16-known-limitations.md) §3.13）；有 `zstack_set_*` 符号（调参链两端各断一次，[20](20-configuration-wiring.md) §4）；env 能设进去（反射覆盖 ≠ 有人读）；字段被复制进下游结构体（`adaptive_*` 四跳全通仍零消费，[16](16-known-limitations.md) §3.14） |
| 双后端能力差异 | `zlcore/src/traits/*.zig` 的 `isSocketApi` 等 comptime 契约 + `@hasDecl` 探测（[09](09-zlcore-dual-backend.md)） | posix 侧行为推断 zlstack 侧（`peerAddr` 就是反例，[17](17-security-boundaries.md) §8） |
| 已知限制 | 各仓 `docs/wiki/` 限制页 + [16](16-known-limitations.md)（跨仓部分） | README 的 Features 段（宣传性，不登记限制） |
| 安全边界 | [17](17-security-boundaries.md) + `*.service` 的"故意不启用"注释 | trait 层"已定义"（定义 ≠ 链路接通） |
| 尚未落地的架构方向 | `docs/p0/p1/p2-*.md`（标 **CURRENT / TARGET** 双状态）+ `zlstack/docs/waf-peer-passthrough-abii-plan.md`（TARGET/待审） | 把方案读成现状；注意 p1 文档 §6 四个 Task 复选框仍 `- [ ]`，而 UDP 代码**已落地**（文档滞后） |

## 5. 检索陷阱（都是实测，不是猜测）

1. **历史压测文档已缺失**：2026-12-31 核查 `zlstack/docs/dual-host-benchmark.md` 与 `zlstack/docs/48H_STABILITY_SOAK_PLAN.md` 均不在当前工作树（仅 git 历史可检索）；`find . -name dual-host-benchmark.md` 无结果。现存摘要见 `zlstack/docs/wiki/12-performance.md` 与 [14](14-performance-baseline.md)。
2. **权威文档章节号有重复（历史记录）**：原 `dual-host-benchmark.md` 中 `## 10` 重复、25 个 H2、仅 §21 标 `CURRENT`；因文件当前缺失，这些章节引用需先恢复文档再核对。
3. **根 `docs/INDEX.md` 已精简为 4 条入口**：项目 Wiki、架构与依赖、跨项目接口对齐、错误语义；
   不再链向空目录，但也**没有**列出 zlcore / zlstack-abi / zlbench / zldns 的仓内入口。
   跨仓工作仍应直接进 [18](18-doc-navigation.md) §2 的逐仓表。
4. **`cross-project-alignment.md` 只在 `docs/` 保留一份**：`zldoc/cross-project-alignment.md`（早期三层架构边界）
   **已删除**，其内容已被 [02-分层架构与依赖方向](02-architecture-and-dependencies.md) 替代。
   `zldoc/` 下的 `pressure_testing_methodology.md`、`regression-test-guide.md` **也已删除**，
   仅 `docs/` 保留权威版本。**引用时统一用 `docs/` 版本。**
   （历史记录：曾经三份同名文档双份存在，`zldoc/` 副本缺状态横幅导致 `HISTORICAL` 警告丢失，已清理。）
5. **`zlstack/.qoder/repowiki/` 是自动生成的中文 wiki**（多层目录），
   与 `zlstack/docs/wiki/`（人工维护，22 页）主题大量重名。
   它由 IDE 生成、不受 `check_doc_links.py` 与 `ci_gate` 覆盖，**不能作为结论依据**，只适合做代码定位线索。
6. **`zlcore/docs/wiki/` 有 19 页但入口叫 `index.md`**：从其他仓的 `Home.md` 风格类推会 404。
7. **根目录 `docs/` 不在任何子仓 git 仓库里，`zldoc/` 是独立 git 仓库**：十个代码仓各自是独立仓库，跨仓 `docs/` 与 `zldoc/` 的评审/门禁依赖根级脚本（`scripts/check_docs_links.py` 等）。
   后果：跨仓文档改动仍需运行根级链接检查（§7 第 5 条），且 `docs/`↔`zldoc/` 同名文档需注意版本差异（§5 第 4 条）。
8. **`ci_gate.sh` 有 6 份，而且 zlink 的目录叫 `script/`（单数）**：`find . -name ci_gate.sh` → zlstack/zlcore/zlquic/zlstack-abi/zlstack-sdk 的 `scripts/` + **zlink 的 `script/`**。
   规模差三倍以上（262 行/12 阶段 ↔ 71 行/5 阶段）。在 zlink 仓里敲 `./scripts/gate/ci_gate.sh` 会直接 `No such file`；
   引用“门禁”时必须带仓名——只有 zlstack 那份是跨仓门禁（[13](13-build-test-gates.md) §8）。
9. **同名源码/索引文件多份，裸文件名会歧义**：`config.zig` 有 **9 份**（zlstack `src/`、zlink `src/core/`、zlcore `src/traits/`、
   zlwebserver `src/core/`、zlstack-abi `src/`、zlquic `src/`、zlbench `src/config/`、zldns `src/` 等）；
   `build.zig` **11 份**（10 个代码仓 + 根工作区）；
   `INDEX.md` **5 份**，另有小写 `index.md` **2 份**。
   本 Wiki 的约定是：**省略仓前缀时指 zlstack**；涉到第二个仓时必须写全路径。
   搜代码时先 `find . -name config.zig -not -path '*/.zig-cache/*'` 看清有哪几份，否则极易改错仓。

## 6. 按任务选路径

| 任务 | 建议顺序 |
|------|----------|
| 第一次接触生态 | [Home](Home.md) → [01 生态地图](01-ecosystem-map.md) → [02 架构与依赖](02-architecture-and-dependencies.md) → 你关心那一层的页面 |
| 写/改一个 App（SDK 消费者） | [03 ABI 契约](03-abi-contract.md) → [04 控制面](04-control-plane-ipc.md) → [05 共享内存](05-shared-memory-dataplane.md) → [11 SDK/CLI 工具链](11-sdk-and-cli-toolchain.md) |
| 排查"连不上/取到 0" | [06 端到端时序](06-end-to-end-flows.md) → [15 运维 Runbook](15-operations-runbook.md) §5（CLI 25 命令）→ 该仓 troubleshooting |
| 换后端（posix ↔ af_xdp ↔ dpdk） | [07 驱动](07-backend-drivers.md) → [07b 选型](07b-backend-selection.md) → [09 zlcore 双后端](09-zlcore-dual-backend.md) → [16](16-known-limitations.md) §2 |
| 做性能测试 / 解读别人的数字 | [14 性能基准](14-performance-baseline.md)（必读 §4 五条解读原则）→ [12 zlbench](12-zlbench-verification.md) → 权威文档原文 §5/§19/§20/§21 |
| 提 PR / 关心 CI | [13 构建与门禁](13-build-test-gates.md) → 各仓 `.github/workflows/` 与各仓 `ci_gate.sh`（**zlstack 无 workflow，跑 `scripts/gate/ci_gate.sh`**；[16](16-known-limitations.md) §4.1） |
| 安全评审 | [17 安全边界](17-security-boundaries.md)（尤其 §8）→ `*.service` → `zlbench/src/security/guard.zig` |
| 判断"这功能是没做还是没接通" | [16 负面清单](16-known-limitations.md) 的 P0/P1/P2/P3 口径 → 对应 `TARGET` 方案文档 |
| 配置改了不生效 / 调参没反应 | [20 配置接线全表](20-configuration-wiring.md) §6（四步定位）→ [16](16-known-limitations.md) §3（零消费名单）→ 该仓 `docs/CONFIG_REFERENCE.md` |

## 7. 维护本页的方法（新增文档时怎么不破坏它）

1. 新文档**必须带状态行**，措辞沿用 §3 的五种标记；`python3 zlstack/scripts/gate/check_doc_links.py --status` 会报缺失。
2. 跨仓结论写进 `zldoc/wiki/`，单仓细节写进该仓 `docs/wiki/`，并在生态层页面留一句指向；
   判据是**这条事实是否需要第二个仓库的证据才成立**。
3. `zlstack` 的文档同步进 `zlstack/docs/INDEX.md`（它是唯一有强制索引惯例的仓）。
4. 复制文档到别处时**保留状态横幅**（§5 第 4 条的教训：横幅是安全信息，不是装饰）。
5. 生态层页面里的相对链接：指向兄弟仓一律 `../../<repo>/...`，指向同层页面用裸文件名；
   改动后至少跑一次链接可达性检查（规则同上）。
   ⚠️ `zldoc/` 不在任何 git 仓库内（§5 第 7 条），所以**必须手工跑**：`check_doc_links.py` 的 `ROOT`/`DOC_DIR`
   指向 zlstack 仓，要验证本层需把它拷到临时位置并改 `ROOT = 工作区根`、`DOC_DIR = zldoc/wiki`，
   或就地用等效脚本。本 Wiki 交付前已逐条验证四维：**800 个相对链接全部可达、260 个跨页 § 引用全部有效、
   代码围栏配对与表格列数 0 问题、502 个反引号内源码路径中 4 个未解析**（那 4 个均为有意引用不存在的路径），
   逐条口径见 §8）。
6. **改动源码后该回看哪几页**（反查索引，`grep` 实测的引用密度）：改完一个文件，按下表回看对应页面里
   与它绑定的结论，比全文搜省事也少遗漏：

| 源码文件 | 被引用 | 主要页面（次数） |
|----------|--------|------------------|
| `zlstack/src/config.zig` | 40 次 / 9 页 | [20](20-configuration-wiring.md)(13)、[04](04-control-plane-ipc.md)(7)、[16](16-known-limitations.md)(5)、[15](15-operations-runbook.md)(4) |
| `zlstack.toml` | 33 次 / 9 页 | [16](16-known-limitations.md)(9)、[20](20-configuration-wiring.md)(6)、[15](15-operations-runbook.md)(5)、[19](19-glossary.md)(4) |
| `zlstack-cli/src/main.zig` | 25 次 / 9 页 | [04](04-control-plane-ipc.md)(9)、[17](17-security-boundaries.md)(3)、[01](01-ecosystem-map.md)(2)、[11](11-sdk-and-cli-toolchain.md)(2) |
| `zlstack/docs/dual-host-benchmark.md` | 16 次 / 7 页 | [14](14-performance-baseline.md)(6)、[07b](07b-backend-selection.md)(3)、[06](06-end-to-end-flows.md)(2)、[19](19-glossary.md)(2) |
| `zlcore/src/traits/socket.zig` | 10 次 / 5 页 | [09](09-zlcore-dual-backend.md)(3)、[03](03-abi-contract.md)(2)、[16](16-known-limitations.md)(2)、[17](17-security-boundaries.md)(2) |
| `zlstack-sdk/src/client.zig` | 8 次 / 5 页 | [11](11-sdk-and-cli-toolchain.md)(2)、[16](16-known-limitations.md)(2)、[20](20-configuration-wiring.md)(2)、[13](13-build-test-gates.md)(1) |
| `zlstack-abi/src/error.zig` | 7 次 / 5 页 | [21](21-error-semantics.md)(3)、[03](03-abi-contract.md)(1)、[04](04-control-plane-ipc.md)(1)、[11](11-sdk-and-cli-toolchain.md)(1) |
| `zlink/src/core/config.zig` | 7 次 / 2 页 | [20](20-configuration-wiring.md)(5)、[08](08-zlink-engine-integration.md)(2) |
| `zlstack/src/ipc/uds/server.zig` | 5 次 / 2 页 | [17](17-security-boundaries.md)(3)、[16](16-known-limitations.md)(2) |
| `zlwebserver/src/core/config.zig` | 5 次 / 2 页 | [20](20-configuration-wiring.md)(4)、[16](16-known-limitations.md)(1) |

> 反查方法（可复现）：对每个源文件统计 `zldoc/wiki/*.md` 中**完整路径**（`<仓>/…`）的命中数再按页汇总
> （2026-12-11 实测：其余 23 页内共 **195 个不同路径 / 719 次引用**；2026-12-31 zldoc/wiki 共 24 页，链接检查以 `python3 scripts/check_docs_links.py` 为准）。三条口径限制：
> ① **不数裸文件名**——`config.zig` 有 7 份（§5 第 9 条），裸名会把别的仓算进来；
> ② **不数本页自身**（本表每行都会出现一次文件名，计进去会虚高）；
> ③ **省略仓名的前缀写法也不数**（如 `traits/socket.zig`、`docs/dual-host-benchmark.md`）：它们无法机械判定归属，
> 所以上表是**下界**——某页若只写了前缀形式，这次引用不会被计入。

## 8. 编写依据

| 主张 | 坐标 / 复现命令 |
|------|-----------------|
| 各仓 MD 与 wiki 页数、入口命名 | §2 的 for 循环命令（实测输出即表） |
| 状态标记五定义与语言约定 | `zlstack/docs/INDEX.md` L1–L13 |
| 链接与状态校验工具及规则 | `zlstack/scripts/gate/check_doc_links.py` docstring（`ROOT`/`DOC_DIR`/`EXEMPT_STATUS`、`--status`） |
| 同名 benchmark 唯一权威版（历史） | 2026-12-31 核查：`find . -name dual-host-benchmark.md` 无结果；历史权威版原在 `zlstack/docs/`，当前仅 git 历史可查 |
| **6 份 `ci_gate.sh` 与 zlink 的 `script/`（单数）** | `find . -name ci_gate.sh -not -path '*/.zig-cache/*'` → 6 条；行数 `wc -l` → 262/147/129/127/109/71 |
| **9 份 `config.zig`、11 份 `build.zig`、5 份 `INDEX.md`** | `find . -name config.zig -path '*/src/*'` → 9；`find . -name build.zig` → 11（10 个代码仓 + 根）；`find . -name INDEX.md` → 5（另 `index.md` 2 份）——均排除 `.zig-cache`/`zig-pkg` |
| 反查索引的引用次数 | 对每个源文件在 `zldoc/wiki/*.md` 里统计**完整路径**（`<仓>/…`）的命中数后按页汇总 → 其余 22 页共 **234 个不同路径 / 470 次引用**（不含本页、不含裸名与前缀写法，故为下界；口径见 §7 脚注） |
| `## 10` 重复、25 个 H2、仅 §21 标 CURRENT（历史） | 原文档当前工作树缺失，无法执行 grep；保留自 2026-12 核查记录 |
| 根 INDEX 死链与缺三仓导航 | `docs/INDEX.md` 第三节；`[ -e zlstack/plans/README.md ]` → 不存在，`ls -la zlstack/plans` → 空目录 |
| `zldoc/` 冗余副本已删除 | `ls zldoc/pressure_testing_methodology.md zldoc/regression-test-guide.md zldoc/cross-project-alignment.md` → `No such file`（均已清理）；`cross-project-alignment` 权威版本仅在 `docs/`
| `.qoder/repowiki` 规模 | `find zlstack/.qoder/repowiki -type f \| wc -l` → 163 |
| 根目录不是 git 仓库 | `cd /root/work1/z-link-net && git status` → `fatal: not a git repository`；十仓各自有 `.git` |
| 链接与四维文档校验 | 临时脚本（已删除）：按 `check_doc_links.py` 规则但 `ROOT` 改为工作区根、`DOC_DIR` 改为 `zldoc/wiki` → `total=800 ok=800 broken=0`；跨页 `§` 引用存活性检查 → `checked=260 problems=0`；反引号内源码路径可解析性 → `checked=506 unresolved=4`（4 个均为**有意引用不存在的路径**：已删除的 scratch 目录里的脚本、作为死链案例被引用的 plans/README.md（两页）、测试用例中的路径字面量（上页 §6.1 已引））；表格列数一致性（只数**未转义**竖线）与代码围栏配对 → 0 问题 |
| 配置字段去向四分类、只写不读名单 | 临时脚本（已删除）：反射取 `pub const Config` 顶层字段名，再在各层目录 grep `\.<字段>`，按 runtime > backend > 上报 > 无 **互斥**归类 → 108 / 33 / 7 / 24（和=172，为 2026-10-31 基线；2026-12-31 当前字段数为 276，四分类尚未重跑）；再**人工区分写入点与读取点**，把自动统计的 24 个收敛到 7 个只写不读字段（`explicit_iface_netmask` 就是被多报的反例）；口径与复现命令见 [20](20-configuration-wiring.md) §3、§5 |
| CI workflow 覆盖 | 2026-12-31 实测 9 个代码仓有 `.github/workflows/`（`zlstack` 无 `.github` workflow，由 `scripts/gate/ci_gate.sh` 承载；zlstack-abi 为 `abi-ci.yml`）；跨语言门禁仍依赖 cargo/go/node/cmake 等本机工具链 |
| p1 文档 Task 复选框滞后 | `docs/p1-udp-path-and-quic-integration.md` §6 四个 `- [ ]`；代码侧已存在 `ShmUdpDesc`、`udp_recv_ready`、`bind_udp_port`、`udp_sub_ring_offset`（[04](04-control-plane-ipc.md)、[05](05-shared-memory-dataplane.md)） |

## 相关页面

- [Home](Home.md)：阅读路径与页面目录（与本页§4 互补：那边是“结论→权威源”，这边是“文档→位置”）
- [16-已知限制清单](16-known-limitations.md)：文档与源码冲突的裁决结果全部登记在该页
- [19-术语表与量化口径](19-glossary.md)：本页§5 提到的多义词逐条定义
- [13-构建系统与测试门禁](13-build-test-gates.md)：`check_doc_links.py` 等文档侧门禁的完整清单
- [20-配置项接线全表](20-configuration-wiring.md)：`CONFIG_REFERENCE.md` 与字段实况的对应关系
