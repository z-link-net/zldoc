# 13 构建系统与测试门禁

> **文档状态：CURRENT（2026-12-31 源码核查）**
> 本页写**跨仓的构建契约与门禁体系**：根工作区如何转发选项、`ci_gate.sh` 的 12 阶段各自防什么、
> 以及"测试数量"这类数字该怎么读。单仓内部约定以各自 wiki 为准。

## 1. 根工作区：一个刻意做得很小的编排层

[build.zig](../../build.zig) 只有 **103 行**，头部一句话概括了它的设计约束：

```zig
// Root options are typed and are forwarded only to the projects that consume
// them. Child projects remain independently buildable with their own options.
```

`build.zig.zon`（`.name = .z_link_net`、`.version = "0.1.0"`、`minimum_zig_version = "0.16.0"`）
声明 **9 条 `.path` 本地依赖**，与 [01](01-ecosystem-map.md) 的子项目清单一致。

聚合表驱动（L15–25）——`sub_projects` 每条带一个 `ProjectOptions` 标签，决定"要不要给它传根选项"：

| 项目 | dep_name | 选项标签 | 收到哪些根选项 |
|------|----------|----------|----------------|
| zlstack-abi / zlink / zlcore / zlquic / zlstack-sdk / zlbench | 同名 | `.defaults` | 只有 `target` + `optimize` |
| zlstack | `zlstack` | `.zlstack` | `backend = @tagName(stack_backend)` |
| zlwebserver | `zlwebserver` | `.webserver` | `enable-zlstack`、`http3` |
| zlstack-cli | `zlstack_cli` | `.cli` | 仅 target/optimize |

> 这张表本身就是**依赖治理的声明**：谁消费哪个选项，写在编排层，不靠子项目自己猜。
> 根未接 `zlcore`/`zlquic` 等 `.defaults` 项目的原因：`-Dbackend` 这类选型**在各仓内部硬编码**
> （zlstack-sdk 固定 `.zlstack`、zlbench 固定 `.posix`，见 [11](11-sdk-and-cli-toolchain.md) §1、[12](12-zlbench-verification.md) §1）——
> 所以根不该提供同名选项。

### 1.1 自动生成的步骤（每仓两个）

循环体（L53–81）为每个子项目派生 `build-<name>` 与 `test-<name>` 两步，方式是**从子构建器里取已注册的 top-level step**：

```zig
if (dep.builder.top_level_steps.get("install")) |install_step| { ... }
if (dep.builder.top_level_steps.get("test"))     |sub_test_step|  { ... }
```

用 `get()` 返回 optional 而非直接解引用，意味着**子项目没有 `test` 步骤时不会炸构建**，只是该步为空——
聚合层的容错写在了这里。另有两条总闸：`build-all`、`test-all`；并且 **`install` 依赖 `build_all_step`**（L102），
即根目录 `zig build` 默认就会把所有子项目编一遍。

### 1.2 派生步骤名清单（可直接复制）

```bash
zig build build-all      test-all
zig build build-zlstack  test-zlstack        # 其余同名规则：
# build-{zlstack-abi,zlink,zlcore,zlquic,zlwebserver,zlstack-sdk,zlstack-cli,zlbench}
# test-{同上}  以及  test-build-options
```

## 2. 根选项 → 子模块的抵达性证明（witness 机制）

普通做法是"根传了选项就假设子项目用上了"。这套生态用**见证模块**把它变成可断言的事实：

| 件 | 位置 | 内容 |
|----|------|------|
| 见证模块 | `zlstack/src/build_options_witness.zig`、`zlwebserver/src/build_options_witness.zig` | 只做一行 re-export，如 `pub const backend = options.backend;` |
| 期望值 | 根 build.zig L83–86 `expected_options` | `stack_backend`（`@tagName`）、`web_zlstack`、`web_http3` |
| 断言 | [build_options_test.zig](../../build_options_test.zig)（10 行） | `expectEqualStrings(expected.stack_backend, stack.backend)` 等 **3 条** |
| 入口 | 根 `zig build test-build-options`（L88–99），且挂进 `test-all`（L100） | |

三重价值：**选项拼错名 → 见证模块编译不过；传了但被子项目忽略 → 断言失败；`test-all` 里必跑**。

而 zlstack `ci_gate.sh` 阶段 3 还加了**负向断言**（L96–103）：

```bash
if run_stage workspace-invalid-backend bash -c '... zig build test-build-options -Dstack-backend=invalid'; then
    fail "invalid root stack-backend was accepted"; exit 3
fi
```

即「非法枚举值必须**非零退出**」。校验器本身也被测，防止它退化成恒真——与
[09](09-zlcore-dual-backend.md) §2 的 `ContractProbe` 反向自测是同一条思路。

## 3. 选项矩阵：根默认值 vs 各仓默认值

| 主题 | 根（`build.zig`） | zlstack | zlcore | zlwebserver | zlstack-sdk | zlbench |
|------|-------------------|---------|--------|-------------|-------------|---------|
| 后端/驱动 | `-Dstack-backend` 默认 **`tap`** | `-Dbackend`/`-Ddriver` 默认 **`tap`** | `-Dbackend` 默认 **`posix`** | — | 硬编码 **`zlstack`** | 硬编码 **`posix`** |
| zlstack 门面开关 | `-Dweb-zlstack` 默认 **`true`** | — | `enable_zlstack` 由 `-Dbackend` 推导 | `-Denable-zlstack` 默认 **`true`** | — | — |
| HTTP/3 | `-Dweb-http3` 默认 **`true`** | — | — | `-Dhttp3` 默认 `true`（另有 `-Dhttp1`/`-Dhttp2`） | — | — |
| 版本注入 | — | — | — | — | `-Dsdk-version` 默认 `0.2.0`（`api_version` 固定 1） | `-Dversion` 默认 `0.5.0`、`-Dgit-sha` 可覆盖 |
| 外部库 | — | `-Dbackend=dpdk` 才链 DPDK | — | — | — | `-Dngtcp2-prefix/-Dngtcp2-lib/-Dstatic-ngtcp2` |
| 其它 | 标准 `-Dtarget/-Doptimize` | `-Dstrip` 等 | `-Denable_deprecated_direct`、`-Denable_tls_test_stub`（测试强制 true） | `-Dtrace`（随 `optimize==Debug`） | — | — |

三个易踩点：

1. **根和 zlstack 的默认后端都是 `tap`**（内存环模拟，[07](07-backend-drivers.md) §5）。
   `zig build` 直接跑通 ≠ 拿到了生产数据面；生产必须显式 `-Dstack-backend=af_xdp`。
2. zlcore 默认 `posix`，而 zlwebserver 默认 `enable-zlstack=true`——
   两者**默认值方向相反**，靠 [10](10-applications.md) §1 的 comptime 门 + `ZLWEBSERVER_DRIVER` 运行期档位调和。
3. SDK/zlbench 的后端是**编译期写死**的，根选项对它们无效（这是 §1 表格中 `.defaults` 标签的原因）。

## 4. 测试规模的口径（怎么数、怎么读）

**静态声明数**（`grep -rhE '^test "' <repo>/src | wc -l`；`find src -name '*.zig'`；`xargs wc -l`，2026-12-31 实测）：

| 仓 | `src/` 命名 test 声明 | `src/` 匿名 test | `src/` .zig 文件 | `src/` 行数 |
|----|----------------------:|----------------:|------------------:|------------:|
| zlstack | **946** | 5 | 369 | 109,105 |
| zlwebserver | 580 | 2 | 160 | 54,401 |
| zlink | 323 | 7 | 94 | 35,239 |
| zlquic | 314 | 5 | 59 | 32,877 |
| zlcore | 285 | 3 | 99 | 33,774 |
| zlbench | 272 | 2 | 110 | 35,128 |
| zlstack-cli | 178 | 2 | 47 | 14,805 |
| zlstack-abi | 169 | 1 | 32 | 8,854 |
| zlstack-sdk | 41 | 1 | 21 | 3,615 |
| zldns | 28 | 1 | 20 | 3,372 |
| **合计** | **3,136** | **29** | **1,011** | **331,170** |

> 另有 `tests/` 目录顶层测试未计入（如 `zlstack-abi/tests/drift_check.zig` 1 条；
> 计入各仓 `tests/` 后为 3,179 命名，见 [16](16-known-limitations.md) §5.8）。

**判读三条规矩**（都有实据）：

- **静态声明数 ≠ 实测执行数**。条件编译、`skip` 与测试集选择都会造成差异；引用权威口径前
  以 `zig build test --summary all` 的 `N/N tests passed` 为准，并看各仓 wiki 的测试页。
- **不要用 `tail` 的输出判成败**。管道截断会打印 `failed command:` 但退出码仍为 0，
  zlink wiki 已把这条写成明文：「判读时以 `--summary all` 的用例计数与退出码为准」。
- **数量下跌本身要被门禁拦住**。zlstack 有 shrink guard（`ci_gate.sh`）：

  ```bash
  # Shrink guard: fail closed if the discovered/executed test count drops below
  # a tracked floor (catches a test file silently stopping being discovered).
  CI_GATE_MIN_TESTS="${CI_GATE_MIN_TESTS:-660}"
  ```

  它防的是「**测试文件静默不再被发现**」——加测试要同步抬高地板值，删测试会立刻红。

## 5. 核心门禁：zlstack `ci_gate.sh` 的 12 个离线阶段

脚本 262 行，`set -Eeuo pipefail`，**默认全离线**（联网的回归/压测阶段要显式开关）。

### 5.1 工件与结果契约（先于阶段）

```bash
LOG_ROOT="${CI_GATE_LOG_ROOT:-/tmp/ci_gate_runs}"
RUN_DIR="$(mktemp -d "$LOG_ROOT/run-$(date -u +%Y%m%dT%H%M%SZ)-XXXXXX")"
trap finish EXIT      # 写 ci_gate_metadata.txt 并打印机读结果行
run_stage(){ ... "$@" > "$RUN_DIR/$name.log" 2>&1; printf '%s\n' "$rc" > "$RUN_DIR/$name.exit"; }
```

每次运行留下**每阶段独立 `.log` + `.exit`**，并输出：

```text
TEST_GATE_RESULT=PASS|FAIL process_exit_code=N run_dir=/tmp/ci_gate_runs/run-...
```

这行是**给上层 CI 解析的记录契约**（由 `src/tests/test_gate_runner.zig` 定义格式）。

### 5.2 12 阶段一览（含各自失败退出码）

| # | 阶段 | 拦的是什么 | 退出码 |
|---|------|-----------|--------|
| 1/12 | `zig build test` + **严格 summary 契约**（`validate_ci_test_summary.py`） | 用例数低于地板、记录格式漂移、失败 | 1 |
| 2/12 | **契约自身的 fixtures**（`test_ci_gate_contract.py`） | 校验器本身退化 | 2 |
| 3/12 | 工作区 typed build-option 断言 + **非法后端必须被拒** | 选项没抵达 / 枚举校验失效 | 3 |
| 4/12 | DPDK 编译门禁（`check_dpdk_compile.sh --self-test` 后正式跑；无 libdpdk 显式 SKIP，`ZLSTACK_REQUIRE_DPDK=1` 升为硬门禁） | 「只有 DPDK 才能发现的编译错误」无声溜过 | 14 |
| 5/12 | 基准门禁自测 + **soak 48h 故障注入单测**（`test_soak_48h*.py`） | 压测判定逻辑自身有 bug | 4 |
| 6/12 | zlstack/zlink 边界审计 `audit_app_ipc_deps.sh --strict` | 分层越界（§6） | 5 |
| 7/12 | `git diff --check HEAD` | 空白错误/冲突标记入库 | 6 |
| 8/12 | 脚本索引一致性 `zlstack.sh list --check` | `scripts/` 下有脚本没进 `README.md` 索引 | 10 |
| 9/12 | 配置文档新鲜度 `gen_config_reference.py --check` | `docs/CONFIG_REFERENCE.md` 与 `src/config.zig` 脱节 | 11 |
| 10/12 | 文档相对链接 `check_doc_links.py` | 文档死链 | 12 |
| 11/12 | 硬编码内网字面量 `check_hardcoded_nets.py` | RFC1918 地址写死、**必须可 env 覆盖** | 13 |
| 12/12 | **zlstack-cli 跨仓静态契约**（键名 + 渲染缓冲区） | §7 的两类静默错值 | 15 / 16 |

可选联网阶段（`--regression` / `--conn-cap` / `--rate-1000` / `--multi-app` / `--all`）：
`regression_test.sh`、`benchmark_conn_capacity.sh --scenario c --gradients 10000,20000`、
`test_rate_1000.sh`、`benchmark_multi_app.sh`，退出码 7/8/9。

### 5.3 一处极具体但有代表性的坑（阶段 1 的注释原文）

```bash
# Capture the two streams separately: the gate record contract is written to
# stdout by src/tests/test_gate_runner.zig, while test std.log traffic goes to
# stderr. Merging them into one file let a log fragment prefix a
# TEST_GATE_RUN line and made the validator count 665 runs for 666 tests.
zig build test > ....stdout.log 2> ....stderr.log
```

**合并 stdout/stderr 会让校验器把 666 个测试数成 665**——日志片段拼到了记录行前面。
这类问题只在全绿环境里看不见，一旦某天真少跑一个测试就正好被抵消掉。
任何"解析构建输出"的门禁都要照此分流。

## 6. 分层边界的三层审计（含到期日与棘轮）

[scripts/gate/audit_app_ipc_deps.sh](../../zlstack/scripts/gate/audit_app_ipc_deps.sh) 的白名单设计：

```bash
# zlink 是协议引擎实现。应用层/控制层/ABI 层不得直接 @import("zlink")；
# 仅允许 adapter、backend（AF_XDP 包类型）与 runtime 协议 owner 引用。
ALLOWED_ZLINK_DIRS=(src/adapter src/backend src/runtime src/io src/core src/dispatch src/observability)   # 7 个
ALLOWED_ZLINK_PATHS=(build.zig src/tests test src/config.zig)                                              # 4 个（config 引 OooMode 属核心类型）
WHITELIST_EXPIRATION_DATE="2026-12-31"
KNOWN_BOUNDARY_VIOLATIONS  # 当前为空表：任何新增 @import("zlink") 落在 ALLOWED_* 之外即 fail-closed
```

三条机制，缺一就退化成文档约定：

| 机制 | 实现 | 作用 |
|------|------|------|
| **白名单目录** | 目录前缀匹配，表外即错 | 允许引擎在 owner 层出现，禁止在门面/ABI 层出现 |
| **到期日强制** | `if [[ "$today" > "$WHITELIST_EXPIRATION_DATE" ]]` → ERROR "Refactoring overdue!" | 例外不会永久化（**2026-12-31 到期**） |
| **棘轮（Ratchet down）** | 白名单里的文件若已不再 `@import("zlink")` → 报错要求**从白名单删除** | 防回退：进度只能朝一个方向走 |

同类审计在其他仓的落位：`zlcore/scripts/ci_gate.sh` Step 2/5 禁止 `@import("zlink")`（[09](09-zlcore-dual-backend.md) §4）、
`zlstack-sdk/scripts/ci_gate.sh` GATE 1（[11](11-sdk-and-cli-toolchain.md) §5）。
**同一条禁令在四个仓各自成立**，所以不存在"绕道泄漏"。

## 7. 跨仓一致性门禁（两处放在"别人的仓"里）

| 脚本 | 所在仓 | 检查内容 | 缺失并列 checkout 时 |
|------|--------|----------|----------------------|
| `zlstack/scripts/gate/check_cli_daemon_key_contract.py` | zlstack（**检查 CLI**） | CLI 解析的每个遥测键在 daemon 侧都有出处；「CLI 解析但 daemon 从未输出的键会**静默读成 0** 并让健康判定报 HEALTHY」 | 降级 SKIP（写 `exit=0` 记录），不阻断单仓 CI |
| `zlstack-cli/scripts/check_render_alias.py` | zlstack-cli（**被 zlstack 调用**：`zlstack/scripts/gate/ci_gate.sh` L205–206 按 `${ZLSTACK_CLI_DIR:-../zlstack-cli}` 拼路径） | 同一条 print 复用格式化缓冲区 → 计数被后来者**覆写成残值** | 文件不存在则 SKIP（写 `exit=0`） |
| `zlstack-abi/tests/check_provider_matrix.py --strict` | zlstack-abi | **头文件声明的每个 `zstack_*` 运行时 API 至少被一个真实 provider 导出**（embedded: `zlstack/src/abi/zstack_exports.zig`；client: `zlstack-sdk/src/client.zig`）；头文件不得残留 `zlstack_<verb>(` 运行时声明；client-only 的零拷贝借用 5 件套必须由 client provider 提供 | sibling 缺失输出 SKIP 返回 0 |

这三条正是 [11](11-sdk-and-cli-toolchain.md) §3「符号前缀契约」与 §8.5「stats.bin 镜像」的**可执行化**：
`zlstack_<verb>` 历史断层（整改台账 F07）由 provider 矩阵守住，
`zstack_*` 门面完整性由 SDK GATE 3（头文件符号 ⊆ 导出表）守住，两侧合起来才是闭环。

## 8. 全生态门禁与 CI 覆盖矩阵

| 仓 | 本地门禁 | 步骤数 | GitHub workflow | 关键外部依赖 |
|----|----------|--------|-----------------|--------------|
| zlstack | `scripts/gate/ci_gate.sh` | **12**（+4 可选联网） | `ci.yml`（含 audit、ReleaseSafe 构建、DPDK gate） | python3、可选 libdpdk |
| zlcore | `scripts/ci_gate.sh` | **5** | `ci.yml` → 调 ci_gate | — |
| zlstack-abi | `scripts/ci_gate.sh` | **6** | `abi-ci.yml`（`test-abi-c` + provider matrix） | C 编译器、python3 |
| zlstack-sdk | `scripts/ci_gate.sh` | **8** | ❌ **无 workflow** | cargo、go、node、cmake |
| zlstack-cli | — | — | `ci.yml` **6 步**（fmt / check-version / build / test / render_alias / e2e_mock） | python3、mock daemon |
| zlquic | `scripts/ci_gate.sh` | **9** | `ci.yml`（`install_ngtcp2.sh` 前置 + 双 job） | libngtcp2 |
| zlink | **`script/`**（注意是**单数**目录）`ci_gate.sh` | **8 离线**（1/2/2b/3/4/4b/4c/4d）+2 联网（5/6） | `ci.yml` 4 步（fmt / build / **`test-all`** / **`test-fuzz-smoke`**） | — |
| zlbench | — | — | `ci.yml`（fmt / ngtcp2 / `test --summary all` / build / release_smoke / init / `test_cli_gate.py` / `test_controlplane_security.sh` / `test_exporters.sh` / `test_integration.sh`） | ngtcp2、python3 |
| **zlwebserver** | — | — | ❌ **无 workflow** | — |

zlink 的构建步骤本身覆盖面最广（`build.zig` L55–272）：
`test`、`test-integration`、`test-perf`、`test-perf-release`、`test-fuzz-smoke`、`test-fuzz-corpus`、
`fuzz-asan`（ASAN 自 fuzz + 语料回放）、`test-all`、`bench-tcp{,-direct}`、`bench-udp{,-direct}`。
**协议引擎是唯一带 fuzz + ASAN 的仓**——它的正确性影响面最大，这与 [02](02-architecture-and-dependencies.md) 的分层定位一致。

**“唯一硬门禁”到底指什么**（口径必须说清，否则会误认为其他仓没门禁）：生态里共有 **6 份** `ci_gate.sh`
（`find . -name ci_gate.sh`）：zlstack/zlcore/zlquic/zlstack-abi/zlstack-sdk 的 `scripts/`，以及 zlink 的
**`script/`（单数）**。它们**各管自己的仓**，规模差三倍以上（262 行/12 阶段 ↔ 71 行/5 阶段）。
zlstack 那一份的特殊性在于**只有它做跨仓检查**（阶段 6 边界审计、阶段 9 配置参考新鲜度、阶段 10 文档链接、
阶段 12 跨仓键名契约），所以它是**生态级**门禁；其余五份是**仓内**门禁。
zlbench 与 zlwebserver 没有 `ci_gate.sh`：前者靠 `POST /api/v1/benchmark` 的 SLA 判定（性能 SLA，非功能正确性）与
`scripts/test_*.sh` 五个脚本 + `scripts/test_cli_gate.py`；后者只有 `scripts/proxy_e2e_check.sh`。
另有两个易误读点：zlink 的阶段 **4b/4d 用 `run_stage_soft`（软门禁，失败不阻断）**，
而阶段 5/6（性能）默认不跑（需 `DO_PERF=1` / `DO_PERF_RELEASE=1`）；zlcore 的门禁**没有 `step` 函数**，
是 5 段顺序脚本（L34–64）。

> ⚠️ 两个覆盖缺口需如实登记：**zlwebserver 与 zlstack-sdk 没有 CI workflow**。
> zlwebserver 有 `zig build test` / `test-http3`（build.zig L123–147）与 `scripts/proxy_e2e_check.sh`、
> `docs/wiki/11-testing-validation.md`，但只在**本地/根 `test-all`** 里被跑到；
> zlstack-sdk 的 8 个 GATE 依赖 cargo/go/node/cmake，只能本地触发。登记于 [16](16-known-limitations.md) §4。

## 9. 提交前动线（按本页推导）

```bash
cd /root/work1/z-link-net
zig fmt --check <改动仓>/src                       # 但只有 2 个仓把它接进了门禁，见下表
zig build test-build-options                        # 根选项抵达性（含 witness）
cd zlcore  && ./scripts/gate/ci_gate.sh && cd ..         # 5 段（Step 1 就是 fmt）
cd zlstack && ./scripts/gate/ci_gate.sh && cd ..         # 12 阶段；改了 ABI/键名/文档必须过
cd zlstack-abi && ./scripts/gate/ci_gate.sh && cd ..     # 6 步：布局断言 + provider 符号矩阵
cd zlink && ./script/ci_gate.sh && cd ..            # 注意目录是 script/（单数）；8 离线段
cd zlquic && ./scripts/gate/ci_gate.sh && cd ..          # 9 步（含 fmt 与配置接线审计）
zig build test-all                                  # 10 仓全量（口径见 §4）
```

**`zig fmt --check` 的落位并不统一**（这一点比“各仓都查格式”更接近事实）：

| 仓 | `zig fmt --check` 在哪里 |
|----|--------------------------|
| zlcore | `ci_gate.sh` Step 1/5（L34–40，fail-closed） |
| zlquic | `ci_gate.sh` step 7（L105–106） |
| zlink | **只在 `ci.yml` L17**（`zig fmt --check src tests`），门禁里没有 |
| zlbench | **只在 `ci.yml` L49–54** |
| zlstack-cli | **只在 `ci.yml` L38** |
| zlstack / zlstack-abi / zlstack-sdk / zlwebserver | **无任何自动格式检查** |

> 上表最后一行是实测：`grep -rn fmt` 在上述四仓的 `ci_gate.sh` / `*.yml` / `build.zig` 里零命中。
> 注意 `build.zig` 里常见的 `std.fmt.*` / `b.fmt(...)` 是**格式化库函数**，不是格式检查，grep 时要排除。
> 后果：这四仓的格式一致性只能靠人工；zlwebserver 与 zlstack-sdk 连 workflow 都没有（§8）。
> 登记于 [16](16-known-limitations.md) §4。

若改了跨进程结构体：先读 [03](03-abi-contract.md) 的 append-only 纪律与 `layout_hash` 机制，
再确认 §7 的 provider 矩阵与 SDK GATE 3 同时仍然通过——**只改一头是最典型的失误**。

## 相关页面

- [02-分层架构与依赖方向](02-architecture-and-dependencies.md)（被门禁守的那张依赖图）
- [03-跨进程 ABI 契约](03-abi-contract.md)（append-only 与 layout_hash：改契约前必读）
- [11-接入工具链：SDK 与 CLI](11-sdk-and-cli-toolchain.md)（8 GATE 与 6 步 CI 的细节）
- [12-压测与验证体系：zlbench](12-zlbench-verification.md)（性能门禁的执行者）
- [14-性能基准与解读原则](14-performance-baseline.md)（阶段 5 的基准判定逻辑）
- [15-运维 Runbook 与脚本入口](15-operations-runbook.md)（`zlstack.sh list` 与脚本索引）
- [16-生态级已知限制与负面清单](16-known-limitations.md) §4（CI 覆盖缺口）

## 编写依据

- 根编排：`build.zig` L1–104 全文；`build.zig.zon` L1–22；`build_options_test.zig` L1–10；
  `zlstack/src/build_options_witness.zig`、`zlwebserver/src/build_options_witness.zig`。
- 选项默认值：`zlstack/build.zig` L30–31；`zlcore/build.zig` L7；`zlwebserver/build.zig` L7–30；
  `zlstack-sdk/build.zig` L14–18、L32–40；`zlbench/build.zig` L16–18、L166、L172–177。
- 规模与测试数：`grep -rn '^test "' <repo>/src <repo>/tests | wc -l` 与
  `find <repo>/src -name '*.zig' | xargs wc -l`（2026-12-31 实测，合计 3,136 命名（+29 匿名）/ 1,011 / 331,170）；
  静态声明数与实测执行数的差异见 §4 与 `zlink/docs/wiki/10-build-testing.md` §5。
- 12 阶段与退出码：`zlstack/scripts/gate/ci_gate.sh` L1–262（含 L34–57 finish/run_stage、L66–68 shrink guard、L96–103 负向断言、L108–127 DPDK、L192–219 CLI 契约）。
- 边界审计：`zlstack/scripts/gate/audit_app_ipc_deps.sh` L50–80、L112–165（7 目录 + 4 路径 + 到期日 + 棘轮）。
- 跨仓契约：`zlstack-abi/tests/check_provider_matrix.py` L1–20 docstring；`zlstack-abi/scripts/ci_gate.sh` L68–106（6 步）；
  `zlcore/scripts/ci_gate.sh`；`zlstack-sdk/scripts/ci_gate.sh` GATE 1/3。
- CI 覆盖：各仓 `.github/workflows/`（2026-12-11 实测 10 个代码仓均有；zlstack-abi 为 `abi-ci.yml`；2026-12-31 未重新审计）+ `grep 'run: '` 逐步取回；
  `zlwebserver/build.zig` L123–147（test / test-http3 步骤）、`zlwebserver/scripts/proxy_e2e_check.sh`。
