# 20 配置项接线全表

> **文档状态：CURRENT（2026-12-31 源码核查；四类流向仍以 2026-10-31 全量人工复核为基线）**
> 生态里「配了」和「生效」之间隔着**四层**。本页给每一层一个入口、一个消费方、一条可复现命令。
> 单仓的字段手册不在本页：`zlstack` 的机器生成全表见
> [CONFIG_REFERENCE.md](../../zlstack/docs/CONFIG_REFERENCE.md)，本页只写**跨仓的通路事实**。

## 1. 结论先行

1. **配置入口有四种形态，不只一种**：扁平 `Config` struct + TOML + env（zlstack）、
   struct + TOML + **逐个显式** env（zlwebserver）、**trait 契约 + 默认实现**（zlcore）、
   **由调用方构造**（zlink 是库，自己不读文件）。把「改了 toml 没效果」当成同一类 bug 会走错方向。
2. **env 机制两仓强弱差异极大**：zlstack 用 `inline for std.meta.fields(Config)` 自动映射
   （新增字段无需写 env 代码，任何 `ZLSTACK_<FIELD>` 都生效）；zlwebserver 现有 **66 个**
   `ZLWEBSERVER_*` 名字（含 `ZLWEBSERVER_CONFIG`/`_CONFIG_FILE` 两个定位项），仍需逐个手写分支。
   同一个直觉在两个仓里结论相反。
3. **未知配置键的处理已改善，但仍不是硬失败**：zlstack 有 `config/toml_validate.zig` 做未知键校验，
   但 `ZLSTACK_CONFIG_STRICT` 缺省为 **false**（`zlstack/src/config.zig`），校验函数在 `!strict` 时直接返回；
   zlwebserver 2026-12 起对未知顶层/段内键**告警并继续加载**（`unknown_key_warnings` 原子计数，
   `src/core/config_parse.zig`），已知键仍生效。→ **拼错键名不会阻断启动**，仍是「配了不生效」的第一大来源。
4. **运行时调参链在两端各断一次**（§4）：SDK 把值存进进程内意图结构后无人发送，daemon 把值存进
   原子变量后无人读取。两个 `zstack_set_*` C 符号**都返回旧值**，看起来像成功。

## 2. 四仓配置入口形态对比

| 仓 | 载体与入口 | 规模（实测） | env 覆盖方式 | 未知键 |
|----|-----------|-------------|-------------|--------|
| zlstack | `zlstack.toml` + `ZLSTACK_*` + 内置默认值 | `Config` 顶层 **177** 字段（`src/config_types.zig`）；toml 出现 **133** 个有效键（含注释形态），与字段交集 **93** | **通用反射**：`applyEnvFieldOverrides`（`inline for`）自动覆盖全字段，支持 bool/u8/u16/u32/usize/u64/`[]const u8`/枚举 | 有校验器，**默认不启用**（strict=false 仅告警） |
| zlink | **无文件入口**：`Config` 由调用方构造 | 顶层 **12** + `TcpConfig` **22** + `TableConfig` **14** | 无（库不读 env） | `validate()` **硬失败**（如 `enable_nagle=true` → `Error.NotSupported`） |
| zlcore | `traits/config.zig`（契约）+ `impl/default/default_config.zig`（默认实现） | 契约面 **22** 个 `pub fn`/`pub const`；两份合计 225 行 | 由宿主应用决定 | 契约层不定义 |
| zlwebserver | `zlwebserver.toml`（9 段：upstreams/keepalive/tuning/tls/proxy/guard/firewall/access_log/metrics）+ `ZLWEBSERVER_*`（**66** 个名字，2026-12-31 实测） | `Config` 顶层字段（以 `src/core/config.zig` 为准） | **逐个显式** if 分支 | 未知键/段**告警但继续加载**（`unknown_key_warnings`） |

一个反直觉点：**zlink 是唯一"配错就起不来"的仓**（validate 硬失败），而 zlstack/zlwebserver 都是
"配错告警后继续默认值"。库层严格、进程层宽松——所以拼写错误一定发生在进程层，不会在引擎层暴露。

另外 **zlquic 只有 1 个调试用环境变量**：`ZLQUIC_NGTCP2_LOG`（仅 hybrid 引擎打开 ngtcp2 协议日志）；
其余参数全部由调用方（zlcore/zlwebserver）传入。

### 2.1 2026-12 新增配置项与开关

| 仓 | 键 / 环境变量 | 默认 | 语义 |
|----|---------------|------|------|
| zlstack | `[global].af_xdp_fail_reason_path` | `/tmp/af_xdp_fail_reason.txt` | AF_XDP 启动失败原因落盘路径；配置值（TOML 或 `ZLSTACK_AF_XDP_FAIL_REASON_PATH`）> `ZLSTACK_XDP_FAIL_REASON_FILE` > 默认 |
| zlstack | `ZLSTACK_SHM_FWD_BUDGET` | `512` | SHM 单轮转发预算（进程内首次读取后原子缓存） |
| zlstack | `ZLSTACK_DISABLE_BULK_FREE` | 未设置 | 设为 `1` 时 DPDK 回退逐包回收，关闭 `rte_pktmbuf_free_bulk` 批量路径 |
| zlstack | `DPDK_QUEUES` / `APP_WORKERS` | 由脚本决定 | `scripts/ops/start_dpdk.sh` 覆盖 DPDK 队列数与 App worker 数 |
| zlwebserver | `[metrics].proc_dir` | 空（按后端取默认目录） | 指标/超时快照目录；优先级 TOML > `ZLWEBSERVER_RUN_DIR` > 默认 |
| zlwebserver | `[tuning].h2_max_streams` | `0`（沿用编译期容量） | HTTP/2 运行时并发流上限，受编译期 `h2_max_streams`（≤128）约束 |
| zlwebserver | `[tuning].zero_copy_tx` | `false` | 直接 UMEM 借出零拷贝发送；非 AF_XDP/DPDK 模式须关闭 |
| zlwebserver | `[firewall].unknown_peer` | `allow` | 对端身份未知时的策略；`reject` 会拦截所有无 IPv4 身份的 TCP 路径 |

2026-12-27 之后的架构/配置变更（已写入 `zlstack/docs/CONFIG_REFERENCE.md`，共 **276** 字段）：

| 仓 | 键 / 环境变量 | 默认 | 语义 |
|----|---------------|------|------|
| zlstack | ~~`shard_direct_enabled` / `ZLSTACK_SHARD_DIRECT`~~、~~`lent_async_tx` / `ZLSTACK_LENT_TX_ASYNC`~~ | 已删除 | Shard-Direct 成为唯一数据面；旧开关从配置模板/Config/校验中移除，保留旧键只会被当作未知键（严格模式拒绝） |
| zlstack | `rx_pull_short_idle_us` / `rx_pull_deep_idle_ms` | `250` / `1` | pull-only RX 空闲退避；deep 值 2026-12-31 由 5ms 降为 1ms 以降低低载尾延迟 |
| zlstack | `app_tx_quantum_bytes` / `app_tx_deficit_cap_bytes` / `app_tx_max_burst_bytes` | `4096` / `16384` / `8192` | Typed TX per-App 字节 DRR 量子/deficit 上限/单轮突发上限 |
| zlstack | `rx_owner_command_budget` | `64` | RX 源属主命令单轮数量预算；耗尽保留 pending 下一轮继续 |
| zlstack | `tx_submit_budget` / `tx_submit_budget_bytes` / `tx_submit_budget_time_us` | `256` / `262144` / `200` | Shard-Direct copy TX 单轮数量/字节/时间预算（0 表示不额外限制） |
| zlstack | `tcp_defer_pure_ack` / `ZLSTACK_TCP_DEFER_PURE_ACK` | `false` | 映射 zlink `tcp.defer_pure_ack`，抑制跨进程部署每请求独立纯 ACK（延迟 ACK 上限由 zlink `tcp.delayed_ack_timeout_ms` 默认 40ms 控制） |
| zlstack | `af_xdp_sched_yield_enabled` / `af_xdp_sched_yield_quiet_streak` / `af_xdp_sched_yield_quiet_interval` / `af_xdp_sched_yield_active_interval` | `true` / `64` / `256` / `1024` | AF_XDP poll 循环周期让出 CPU 的档位与间隔（原硬编码） |
| zlstack | `af_xdp_napi_kick_interval_rounds` / `af_xdp_napi_kick_min_interval_us` / `af_xdp_idle_wakeup_interval_us` | `32` / `1000` / `100000` | NAPI kick 候选轮间隔/最小 sendto 间隔/阻塞态安全网唤醒间隔 |
| zlstack | `app_shard_engine_probe_interval_rounds` / `worker_idle_medium_rounds` / `worker_idle_deep_rounds` | `8` / `16` / `64` | AppShard engine 探针周期与 App worker 空闲退避轮数 |
| zlwebserver | `[tuning].h2_max_streams` / `zero_copy_tx`、TLS/代理/健康检查相关键 | 见 zlwebserver 文档 | H2 运行时流上限、直接 UMEM 零拷贝 TX；默认 TLS 后量子混合套件、代理鉴权/ACL/缓存/重试/慢启动/粘性会话/主动健康检查/IPv6 上游 |

> 提醒：`zlstack` 当前字段数已达 **276**（`CONFIG_REFERENCE.md` 机器生成口径）；下文的
> 四类流向计数（108/33/7/24）是 2026-10-31 的旧人工复核基线，新增字段尚未重新归类。

## 3. zlstack 的字段流向哪里

`Config` 是**扁平**结构，定义已从 `src/config.zig` 迁到 **`src/config_types.zig`**（`config.zig` 仅
`pub const Config = config_types.Config`）；`src/config/{backend,ipc,obs,worker}_config.zig`
是 TOML **解析用的分层视图**，除 `worker_config` 被 `ipc/uds/register.zig` 复用外，
**其余三个只被 `config.zig` 自己引用**——不要以为改了子结构就改了运行时行为。

> **数字基线**：2026-12-31 `CONFIG_REFERENCE.md` 机器生成口径为 **276** 个 `Config` 字段
>（2026-12-11 曾为 177，随后新增 Shard-Direct/调度/RX 预算等字段并删除 `shard_direct_enabled`、
> `lent_async_tx` 等）；下面的四类流向**仍是 2026-10-31 的全量人工复核结果（108/33/7/24，和=172）**，
> 新增字段尚未重新归类。引用四分类时请同时说明这是旧基线，不要与当前 276 混用。

按「字段名在 `zlstack/src` 内是否被 `config.zig` 以外的**生产代码**以成员访问方式读取」实测，
四类**互斥**归类（优先级 runtime > backend > 上报 > 无）：

| 流向 | 字段数 | 含义 |
|------|-------:|------|
| 抵达 **runtime**（含 `protocol_engine_factory`） | **108** | 影响引擎/运行时；其中约 **50** 个直传 zlink `Config`（factory 里 `zcfg.` 出现 57 次） |
| 只抵达 **backend**（驱动） | **33** | AF_XDP/DPDK 的 ring、UMEM、bpf map 等；**只在对应驱动生效** |
| 只抵达 **ipc / mgmt / observability** | **7** | 只用于上报与展示，不改变行为 |
| **生产代码里零消费者** | **24** | 接线存疑（部分仅被单测访问），见下 |

⚠️ 口径限制（必须一起引用）：匹配式是「任意 `.<字段名>` 成员访问」，因此**同名字段会被算重**
（例如 `max_events` 既属于 `Config` 也属于 IPC 响应结构）——前三行是**上界**；
而第四行「零消费者」把**只在 `config.zig` 内部被读**的字段也算进去了（归类粗粒度所致），
因此只会**多报不会漏报**，是死配置的**下界**。反例：`explicit_iface_netmask` 被自动探测门控读取
（`load()` L1472/L1481），属于「被多报」。

人工复核后**确认写入点之外无任何读取点**的字段已于 2026-12-20 清理（记录见 [16](16-known-limitations.md) §3.13）：

- **已删除 6 个死字段**：`af_xdp_mode`、`af_xdp_bind_try`、`af_xdp_try_xsk`、`af_xdp_poll_fd`、`af_xdp_port`、`explicit_iface_ipv6`（`Config`/`TomlConfig`/`WorkerConfig` 定义与映射一并移除）。旧配置若仍写这些键：非严格模式按未知键告警，`ZLSTACK_CONFIG_STRICT=true` 拒绝启动。
- **更正：`rt_tcp_msl_ms` 不是死配置**——`mgmt_sysctl.zig` 的 `zlink.tcp_msl_ms` 运行时写路径读取 `rtTcpMslMs()`（getter 有真实调用点），保留。
- **更正：`flow_ctrl_enabled` / `flow_ctrl_sample_interval_ms` 是已接线字段**——它们是 `[zlink]` 段 TOML 键（`config.zig` 映射，`backend/af_xdp/flow_ctrl.zig` 消费）；此前只是 `zlstack.toml` 的注释放错了区块，现已移入 `[zlink]` 段。

自适应阈值三字段 `adaptive_low_load_qps`/`adaptive_high_load_qps`/`adaptive_sample_interval_ms` 已从 `Config`/`TomlConfig`/`WorkerConfig` 全部移除（2026-12-20）。`worker_mode = "adaptive"` 仍与 `many_to_many` 等价（`runtime/core/runtime.zig` `.adaptive` 分支同样调 `driveQueueLocal`；`bootstrap.zig` 合并判断）——若未来实现分档调度，需重新引入阈值字段；在此之前模式别名保留但不产生分档行为（[16](16-known-limitations.md) §3.14）。

## 4. 运行时调参链：SDK 侧已收口，daemon 侧仍分层

`zstack_set_max_connections` / `zstack_set_close_timeout` 由 daemon 拥有。2026-12-06 起 SDK 侧不再“记录意图并返回旧值”：

- `set_max_connections` / `set_close_timeout` 恒返回 `ZLSTACK_CONFIG_NOT_SUPPORTED`（`0xFFFFFFFF`），不修改任何状态；
- `set_numa_node` 返回 `NOT_SUPPORTED`；
- `set_log_level` / `set_logger` 在 SDK 内真实过滤/回调；
- `set_cpu_affinity` 对当前线程调用 `sched_setaffinity`；
- `set_poll_timeout` 成为 `zstack_poll_events(timeout_us < 0)` 的 SDK-local 默认值。

daemon / embedded provider 仍保留 `rtSetMaxTcpConn` / `rtSetTcpMslMs` 等实现，mgmt 面可以读写这些原子；但热路径是否消费它们取决于引擎层，应用不应把 SDK setter 当作 daemon 配置入口。连接上限与关闭超时请以 `zlstack.toml` 为准。

## 5. 复现命令

```bash
cd /root/work1/z-link-net

# ① 字段规模与 toml 键交集（Config 字段数见 docs/CONFIG_REFERENCE.md 当前共 276；toml 键交集随新增字段变化）
#    注意：zlstack 的 Config 本体在 src/config_types.zig，不在 src/config.zig
python3 - <<'PY'
import re, pathlib
ROOT = pathlib.Path(".")

def top_fields(path, name="Config"):
    t = (ROOT / path).read_text(errors="ignore")
    m = re.search(r"pub const " + name + r"\s*=\s*struct\s*\{", t)
    i, depth, body = m.end() - 1, 0, []
    while i < len(t):                      # 按大括号深度取 struct 体
        ch = t[i]
        if ch == "{": depth += 1
        elif ch == "}":
            depth -= 1
            if depth == 0: break
        body.append(ch); i += 1
    d, out = 0, []
    for ln in "".join(body).split("\n"):    # 首行就是 “{”，所以 d 从 0 开始累加
        s = ln.strip()
        if d == 1 and ln.startswith("    ") and re.match(r"^[a-z_][a-z0-9_]*\s*:", s):
            out.append(s.split(":")[0].strip())
        d += ln.count("{") - ln.count("}")
    return out, t

for p in ["zlstack/src/config_types.zig", "zlink/src/core/config.zig",
          "zlwebserver/src/core/config.zig"]:
    fs, _ = top_fields(p)
    print(f"{p:38s} Config fields={len(fs)}")

fs, _ = top_fields("zlstack/src/config_types.zig")
toml = (ROOT / "zlstack/zlstack.toml").read_text()
keys = set(re.findall(r"^\s*#?\s*([a-z_][a-z0-9_]*)\s*=", toml, re.M))   # 含注释形态的键，排除纯数字值
print("toml keys=", len(keys), "∩Config=", len(keys & set(fs)))
PY

# ② env 机制对比
grep -n 'inline for (std.meta.fields(Config))' zlstack/src/config.zig      # 通用反射（L1292）
grep -c 'envValue("ZLWEBSERVER' zlwebserver/src/main.zig                    # 手写分支数
grep -rho 'ZLWEBSERVER_[A-Z0-9_]*' zlwebserver/src | sort -u              # 66 个名字

# ③ 未知键默认忽略
sed -n '817,824p' zlstack/src/config.zig          # strict 由 ZLSTACK_CONFIG_STRICT 决定，缺省 false
sed -n '63,78p'  zlstack/src/config/toml_validate.zig   # if (!strict) return;
grep -ic unknown zlwebserver/src/core/config.zig # 0

# ④ 字段去向（互斥四分类，实测：108 / 33 / 7 / 24，和=172）与只写不读字段逐个确认
#    注意：确认“死”要看**是否存在读取点**，不是看命中行数（定义/解析/写入都是命中）
#    2026-12-20 清理后，下列 6 个死字段应零命中（含 config.zig）：
grep -rn '\baf_xdp_mode\b\|\baf_xdp_bind_try\b\|\baf_xdp_try_xsk\b\|\baf_xdp_poll_fd\b\|\baf_xdp_port\b' zlstack/src
grep -n "explicit_iface_netmask\|explicit_iface_ipv6" zlstack/src/config.zig   # netmask 在自动探测门控有读；ipv6 标记已删
grep -rn "rtTcpMslMs" zlstack/src --include='*.zig' | grep -v config.zig       # 有真实调用点（mgmt_sysctl.zig）

# ⑤ 运行时调参断点
grep -rn 'g_config_intent' zlstack-sdk/src | grep -v 'g_config_intent\.\w* ='
grep -rn 'rtMaxTcpConn\|rtTcpMslMs' zlstack/src | grep -v 'config.zig'

# ⑥ adaptive_* 阈值已移除（2026-12-20）；worker_mode=adaptive 仍与 many_to_many 同分支
grep -rn "adaptive_low_load_qps" --include=*.zig zlstack/   # 应零命中
grep -n -A4 "switch (self.worker_mode)" zlstack/src/runtime/core/runtime.zig   # adaptive ⇒ driveQueueLocal
```

脚本口径提醒：②里 `ZLWEBSERVER_*` 的 66 个**含** `ZLWEBSERVER_CONFIG`/`_CONFIG_FILE`
（定位配置文件，不是配置项）；④的四分类靠 `if/elif` 互斥实现，完整脚本与字段级清单未附在本页
（本页只给出口径与代表样本；要复算全量需先取 §5 ① 的 177 个字段名，再逐字段到
`zlstack/src/{runtime,backend,ipc,observability}` 下 grep `\.<字段>`）。

## 6. 用这张表排查「配了不生效」

按命中率从高到低走，四步：

1. **键名对不对**：`ZLSTACK_CONFIG_STRICT=true` 重跑一次 daemon（§2 表末列），
   让未知键从"静默忽略"变成报错——这是**唯一能自动发现拼写错误**的开关。
2. **字段到不到那一层**：先查本页 §3 的 24/8 名单，再 `grep -rn '\.<字段>' <仓>/src | grep -v config`。
   零命中 = 死配置，不要再往运行参数方向排查。
3. **是不是运行时改的**：SDK `Set_*` 中 daemon-owned 项返回 `ZLSTACK_CONFIG_NOT_SUPPORTED`；真正生效的运行时配置见 §4；
   要改容量/超时请改 `zlstack.toml` 后重启 daemon。
4. **档位对不对**：同一份 toml 在 `tap` 与 `af_xdp` 下的生效面不同（只到 backend 那 **33** 个字段
   只在对应驱动里被读）。先确认 `ZLSTACK_BACKEND` / `ZLWEBSERVER_DRIVER`（[15](15-operations-runbook.md) §3.3）。

## 相关页面

- 配置字段手册与热重载：[15](15-operations-runbook.md) §6（env 通用机制原文）、§3.3（档位）
- 死配置与误导条目全集：[16](16-known-limitations.md) §2.7、§3
- 引擎侧配置映射与钳制：[08](08-zlink-engine-integration.md) §4.1–4.2
- zlcore 契约层（trait 形态的配置面）：[09](09-zlcore-dual-backend.md)
- 术语与量化口径：[19](19-glossary.md) §5
- 文档导航与权威源对照：[18](18-doc-navigation.md)

## 编写依据

| 主张 | 源码坐标 |
|------|----------|
| 四仓入口形态与规模（172/12+22+14/22/18；toml 127 键、交集 89） | `zlstack/src/config.zig`、`zlink/src/core/config.zig` L83/L165、`zlcore/src/traits/config.zig`、`zlcore/src/impl/default/default_config.zig`、`zlwebserver/src/core/config.zig`、`zlstack/zlstack.toml` |
| env 通用反射 vs 逐个显式 | `zlstack/src/config.zig` L1289–1310（`inline for`+类型分支）、L1360（`[]const u8`）；`zlwebserver/src/main.zig` L68–90 |
| 未知键默认忽略 | `zlstack/src/config.zig` L817–824；`zlstack/src/config/toml_validate.zig` L63–78；`zlwebserver/src/core/config.zig`（`grep -i unknown` 零命中） |
| 子结构仅为解析视图 | `zlstack/src/config/{backend,ipc,obs,worker}_config.zig` 的 import 面（`grep -rln` 只命中 `config.zig`，`worker_config` 另见 `ipc/uds/register.zig`） |
| 7 个只写不读字段 -> 2026-12-20 清理 6 个（历史证据） | 原定义 `zlstack/src/config.zig` L95/L229/L261/L262/L264/L275/L427；写入点 L905/L1018/L1045/L1046/L1048/L1057/L1311。清理时更正：`rt_tcp_msl_ms` 由 `mgmt_sysctl.zig` 的 `zlink.tcp_msl_ms` 真实读取（不是死字段）；`explicit_iface_netmask` 在自动探测门控被读取，保留 |
| `adaptive_*` 四跳全通零消费 -> 2026-12-20 移除 | 原定义 `config.zig` L167/L169/L171、`config/worker_config.zig` L55/L57/L59；`.adaptive` 与 `many_to_many` 同分支：`runtime/core/runtime.zig` L189–193；`runtime/core/bootstrap.zig` L297、L334 |
| `flow_ctrl_*` 原被误记为“只在 toml 注释中” | 实为 `[zlink]` 段键：`config.zig`（TomlConfig + apply）、`backend/af_xdp/flow_ctrl.zig` 消费；2026-12-20 已将 `zlstack.toml` 注释移入 `[zlink]` 段 |
| SDK 侧断点 | `zlstack-sdk/src/client.zig` L401、L1067–1085；`zlstack-sdk/src/config_set.zig` L1–36；`zlstack-sdk/include/zlstack.h` L47、L139 |
| daemon 侧断点 | `zlstack/src/abi/zstack_exports.zig` L136–142；`zlstack/src/abi/zig_api.zig` L1653–1654；`zlstack/src/abi/v1_api.zig` L318–327；`zlstack/src/config.zig` L426–427、L553–573、L1510–1511 |
| 引擎真实读取点 | `zlstack/src/runtime/core/protocol_engine_factory.zig` L10、L25（`zcfg.` 共 57 处）；`zlink/src/core/config.zig` L83；`zlink/src/core/engine_session_api.zig` L1136；`zlink/src/core/tcp/engine_tcp.zig` L1663 |
| TIME_WAIT 双套时间 | `zlstack/src/runtime/core/shard_gc.zig` L84–85 |
| zlink validate 硬失败 | `zlink/src/core/config.zig` L283–285、L448–450 |
