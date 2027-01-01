# 15 运维 Runbook 与脚本入口

> **文档状态：RUNBOOK（2026-12-31 源码核查）**
> 本页是**跨仓的运维动线**：入口脚本在哪、systemd 单元怎么落的、故障时按什么顺序敲 CLI、容灾怎么切、
> 以及**两条启动路径（开发态脚本 vs 生产 unit）的实际差异**——这个差异是当前最容易踩的坑。
> 单条命令的完整参数以 `zlstack/scripts/README.md` 与 `zlstack-cli` 的 `--help` 为准。

## 1. 唯一入口：`zlstack.sh`（分发器，不做实事）

`zlstack/scripts/` 有 **70 个 `.sh`/`.py`**，`README.md` 索引 **80 条 / 13 节**。为避免"第二份文档漂移"，
[scripts/zlstack.sh](../../zlstack/scripts/zlstack.sh) 把**说明的唯一来源**定成 README 表格本身：

```text
# 背景：scripts/ 下已有 50+ 脚本，入口分散且部分脚本缺少 --help。本脚本提供
# 统一发现与执行通道，脚本说明直接取自 scripts/README.md 的索引表，避免第二份
# 文档漂移；`list --check` 可 fail-closed 校验「磁盘有脚本但 README 未登记」。
# 约束: 本脚本只做分发，不改变任何脚本的默认行为；所有实际执行都发生在子进程。
```

```bash
cd zlstack
./scripts/zlstack.sh list              # 全部脚本 + 一行说明
./scripts/zlstack.sh list --check      # CI 用：索引与磁盘不一致即非零（ci_gate 阶段 8，退出码 10）
./scripts/zlstack.sh describe <name>   # README 说明 + 文件头注释
./scripts/zlstack.sh run <name> [args] # 透传参数与退出码
```

实现细节值得抄：**索引条目从 README 表格第 2/3 列 `awk` 提取**（去掉 `**` 与反引号），只收 `.sh`/`.py` 结尾的行；
路径解析顺序是 `scripts/` → `../tools/bench/`（README 第十一节索引了 bench 工具）；
`list --check` 用**进程替换做集合比对，不落临时文件**，注释说明原因是"兼容只读 /tmp 的受限环境"。

每个脚本都自带标准 `--help`：打印文件头连续注释块（`awk 'NR>1 && /^#/{...}{exit}'`），
**不依赖行号**，所以编辑脚本不会让帮助文本错位。

## 2. 部署：unit 不引用仓库路径

[scripts/ops/install_systemd.sh](../../zlstack/scripts/ops/install_systemd.sh)（148 行）头部写明设计目标：

```text
设计目标：unit 不再引用仓库路径（/root/work1/...），服务以非 root 用户 zlstack 运行。
```

它负责创建 `zlstack` 用户/目录、安装 unit 到 `/etc/systemd/system`、落 `/etc/zlstack/*.env`，
并安装 [scripts/sysctl/90-zlstack.conf](../../zlstack/scripts/sysctl/90-zlstack.conf)：

```ini
# AF_XDP 用户态接管数据面后，内核不应代答非本机 VIP 的 ARP。
# 由 scripts/ops/install_systemd.sh 安装；不再在 unit 的 ExecStartPre 里 sysctl -w。
net.ipv4.conf.all.arp_ignore = 1
net.ipv4.conf.default.arp_ignore = 1
```

**"内核代答非本机 VIP 的 ARP"**这件事正是 [07b](07b-backend-selection.md) 里多 VIP 打流拓扑能否成立的前提，
所以它不是可选优化项，而是部署必做项。

### 2.1 `zlstack.service`（daemon）

| 维度 | 落地 | 原因（unit 内注释原文归纳） |
|------|------|------------------------------|
| 身份 | `User=zlstack` + `AmbientCapabilities=CAP_NET_ADMIN CAP_NET_RAW CAP_BPF CAP_PERFMON CAP_SYS_ADMIN CAP_IPC_LOCK CAP_SYS_RESOURCE`（BoundingSet 同集）+ `SecureBits=keep-caps` | 非 root 运行；`CAP_SYS_ADMIN` **仅**用于 ExecStartPre 的 bpffs mount/pin |
| 启动风暴 | `StartLimitIntervalSec=300` / `StartLimitBurst=5` | 「backend/配置错误时 zlstackd 会 exit(1)，避免无限重启」——与 [07](07-backend-drivers.md) §1 的 fail-closed 取向配套 |
| 准备步骤 | `ExecStartPre=+ ethtool -L $ZLSTACK_IFACE combined 4`、`+ ethtool -G ... rx 4096 tx 4096`、`+ install -d -o zlstack ... /sys/fs/bpf/zlstack`、`+ build_bpf.sh mount $ZLSTACK_IFACE plugin`；`ExecStopPost=+ build_bpf.sh unmount` | `+` 前缀＝这些步骤以 root 执行，主进程仍是 zlstack 用户 |
| 资源 | `LimitMEMLOCK=infinity`、`LimitNOFILE=1048576`、`RuntimeDirectory/StateDirectory/LogsDirectory=zlstack`（mode 0750） | UMEM/XSK 需要 pin；fd 数对应 C10k+ 容量口径 |
| 优雅退出 | `KillSignal=SIGTERM`、`TimeoutStopSec=30` | 「留足时间释放 XSK/UMEM、IO owner 与 worker 线程」——超时即 SIGKILL，走 [06](06-end-to-end-flows.md) §6 的崩溃 claimant 路径 |
| 日志 | `StandardOutput/Error=journal`、`SyslogIdentifier=zlstackd` | 但 `PrivateTmp` **不开**，因为 `/tmp/zlstack.diag` 需外部可见 |
| 加固 | `NoNewPrivileges`、`ProtectSystem=full`、`ProtectHome/ControlGroups/KernelModules/Clock/Hostname`、`RestrictSUIDSGID/Realtime`、`LockPersonality`、`SystemCallArchitectures=native`、`RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK AF_PACKET` | unit 明文列出**故意不启用**的三项及原因：`ProtectKernelTunables`（XDP/ethtool 需写 /sys）、`PrivateDevices`（网卡设备/大页）、`PrivateTmp` |

> 这份"不启用清单 + 原因"是安全边界的正面证据，展开见 [17](17-security-boundaries.md) §4。

### 2.2 `zlwebserver.service`（应用）——最小权限的对照样本

`Requires=zlstack.service` + `After=zlstack.service`；**不给任何 capability**
（注释：「应用层通过 UDS + SHM 访问数据面，不需要任何网络管理能力」）；
`ProtectKernelTunables=true`、`PrivateTmp=true`、`RestrictAddressFamilies` 去掉了 `AF_PACKET`；
只共享同一个 `ZLSTACK_IPC_PATH`。这正是 [02](02-architecture-and-dependencies.md) 分层在部署层的镜像。

### 2.3 zlbench 侧的两个 unit

[zlbench/scripts/systemd/](../../zlbench/scripts/systemd/) + `install_zlbench_units.sh`：
`zlbench-ui.service`（`ZLBENCH_UI_HOST=127.0.0.1`、`ZLBENCH_UI_PORT=8091`、`ZLBENCH_JOB_STORE=/var/lib/zlbench-ui/jobs.jsonl`）
与 `zlbench-agent.service`（`127.0.0.1:9091`，`StateDirectory` 保证重启不丢报表）。两条注释是运维纪律的范本：

```text
# 绑定与 token 一律来自 env 文件，绝不写在 ExecStart 上（ps / systemctl show 可读）
# 默认回环：对外监听必须显式改 ZLBENCH_UI_HOST 并配 ZLBENCH_API_TOKEN；
# 未配 token 时 2026-12 起只打印 [WARN] 并继续启动，不再 fail-closed
```

后者尤其重要：**unit 不复制安全策略**；未配 token 的对外绑定会以无鉴权状态运行（见 [12](12-zlbench-verification.md) §7、[17](17-security-boundaries.md) §2）。

## 3. 启停：两条路径不等价（本页最需要注意的一节）

### 3.1 开发/联调路径：`start_af_xdp.sh`

```bash
cd zlstack
./scripts/ops/start_af_xdp.sh build | start [N] | stop | restart [N] | status
```

`status_all` 检查三件事：`pgrep -a zlstackd`、`/tmp/zlwebserver_*.pid` 逐个 `kill -0` 存活判定、`bpftool net list`。
DPDK 对应 `start_dpdk.sh`（vfio-pci 绑定与大页，见 [07b](07b-backend-selection.md) §7）；
多队列/多实例另有 `start_af_xdp_multi.sh`。`restart_clean.sh`（77 行）用于"清残存进程/SHM/UDS 后重启"。

### 3.2 生产路径：`systemctl start zlstack zlwebserver`

### 3.3 差异表（实测自 unit 与源码，不是推测）

| 项 | 开发态脚本 | systemd unit | 后果 |
|----|-----------|--------------|------|
| IPC socket | 默认 `DEFAULT_MGMT_PATH = "/var/run/zlstack-mgmt.sock"`（`zlstack/src/config.zig` L12，`zlstack.toml` L40 同值） | 覆盖为 `ZLSTACK_IPC_PATH=/run/zlstack/zlstack.sock`、`ZLSTACK_MGMT_PATH=/run/zlstack/zlstack-mgmt.sock` | **`zlstack-cli` 不带 `-s` 时找不到管理面**：CLI 只自动连接 `contract.paths.mgmt`（`/var/run/zlstack-mgmt.sock`），unit 用的路径不在其中。systemd 部署下必须 `zlstack-cli -s /run/zlstack/zlstack-mgmt.sock <cmd>` |
| App 驱动档位 | 基准记录与脚本多用 `user-direct`（§20「4 App × user-direct 零锁直连」） | `Environment=ZLWEBSERVER_DRIVER=user`（DecoupledSocketAdapter） | **性能数据的口径与 unit 默认不一致**：`user` 走解耦适配器，`user-direct` 直连 `zlcore.impl.socket`（`zlwebserver/src/main.zig` L546–556，默认值就是 `user-direct`）。拿 unit 的部署去比 §19/§21 的数字必然对不上 |
| 进程管理 | `nohup` + `/tmp/*.pid` | systemd 生命周期 + `RuntimeDirectory` | `restart.sh` 里的 `pkill -9` 与 systemd 的 `Restart=always` 会互相打架 |
| 大页/网卡 | 脚本内直接 `ethtool`/`sysctl` | 只在 `ExecStartPre=+` 里做队列与 ring；sysctl 走 `/etc/sysctl.d/` | 手动 `sysctl -w` 的改动重启后消失，unit 路径不会 |

> `MALLOC_ARENA_MAX=4` 只出现在 `zlstack.service`（`start_webserver.sh` 里也手动设了）——
> 它限制 glibc malloc arena 数，属于"用户态栈 + 多 worker"场景的固定经验项，别在 systemd 之外漏掉。

**注册为待办**：`ZLSTACK_MGMT_PATH` 走的是 config.zig 的通用覆盖机制（§6），daemon 侧读得到；
缺的是 **CLI 侧候选路径**。登记于 [16](16-known-limitations.md) §6。

## 4. 环境准备与上线前自检

| 工具 | 覆盖 | 关键判定 |
|------|------|----------|
| [scripts/diag/zlstack_doctor.sh](../../zlstack/scripts/diag/zlstack_doctor.sh)（**607 行**） | 6 类：CPU 拓扑与 NUMA 亲和、内核版本/BPF 选项/`memlock` 上限、HugePages 预留与 hugetlbfs 挂载、**网卡驱动兼容性与 AF_XDP 零拷贝支持分级**及 RSS 队列、ring buffer/MTU/offload 特性、运行时目录权限与必备工具链 | 输出「一键诊断汇总 + 针对性修复建议脚本」，目标是"杜绝 90% 的初始部署与配置错误"。AF_XDP 内核门槛与 `zc_policy` 见 [07b](07b-backend-selection.md) §3–4 |
| `zlstack-cli doctor` | 环境与连通性自检（UDS / daemon / stats.bin / 延迟文件） | 纯客户端命令，`raw = null`（不依赖 daemon 应答也能跑） |
| `scripts/joint_debug/http_probe.sh <SUT_IP> <PORT> <path> <out>` | 用户态 HTTP 最小冒烟 | 通过标准：输出 `HTTP/1.1 200` **且** curl 退出码 0 |
| `scripts/diag/verify_rss_distribution.sh` | Toeplitz 是否真的把多源 IP 分到多队列 | 多 VIP 打流的前置证明（[12](12-zlbench-verification.md) §5） |
| `scripts/diag/verify_ipv6_dualstack.sh` | 双栈可用性 | 对齐 zlink IPv6 面（[08](08-zlink-engine-integration.md) §7） |
| `scripts/diag/host_numa_diagnose.sh` | NUMA 跨节点访存 | 绑核策略输入（§20 的 App 绑 8–15 / daemon 绑 0–7） |
| `scripts/diag/enable_pcap_mirror.sh` | 镜像抓包开关 | 配合 `CLI mirror` 视图 |

## 5. 故障定位动线（CLI 是主要武器）

`zlstack-cli` 的 **25 个子命令**按四组呈现（分组标题的唯一来源是 `CommandGroup` 枚举，帮助与补全都从它生成）：

| 组 | 标题 | 命令 |
|----|------|------|
| `panorama` | 全维度分类诊断子命令（2026-12-20 视图文件改 snake_case，如 `bpf_state.zig`；`--output` 使用 `O_NOFOLLOW`） | `top`（全景看板：架构/吞吐/RSS 分流/时延/丢包）、`flow`、`latency`（逐阶段分位数，源 Prometheus 直方图）、`pipeline`（SPSC 环 + Shard 分流均衡）、`tx`、`drop`（全链路丢包归因诊断树）、`capacity`（8 级流水线容量利用率与首要瓶颈）、`ss`、`workers`/`sw`（偏斜与空转判定）、`io-plane`（队列 owner / flow-listener 路由 / **failure_reason**）、`all`、`mirror`、`stats`、`dump-parse`（离线崩溃黑匣子） |
| `deep` | 增强深度诊断子命令 | `conn-stats`→`show pipeline`、`ring-depth`→`show queue`（硬件环 + SPSC lane + 背压）、`bpf-state`→`show info`（`xdp_ports`/`xsks_map`）、`cc-stats`→`show tx`（ring 背压 / **UMEM 水位仲裁**） |
| `workflow` | 场景化一键联合诊断 | **`diag-latency`**（latency → pipeline → tx）、**`diag-drop`**（drop → ss → capacity）、**`diag-capacity`**（capacity → pipeline → nic） |
| `utility` | 辅助命令 | `doctor`、`log-level`→`log set-level`（err/warn/info/debug，**运行期可调，不用重启 daemon**）、`completion`（bash/zsh/fish） |

值班起手式（三条就够定位大类）：

```bash
zlstack-cli -s /run/zlstack/zlstack-mgmt.sock doctor        # 连得上吗
zlstack-cli ... top                                         # 哪一层不对劲
zlstack-cli ... diag-drop                                   # 丢包归因一键串三条视图
```

`--json` 供机器消费、退出码语义与"daemon 不可达"降级见 [11](11-sdk-and-cli-toolchain.md) §8.3–8.4。
`log-level` 是**唯一能改 daemon 状态的命令**，其余全是只读视图（这是安全边界，见 [17](17-security-boundaries.md) §2）。

现场全量取证用 [scripts/diag/collect_diagnostic.sh](../../zlstack/scripts/diag/collect_diagnostic.sh)（336 行，9 类）：
系统与硬件（内核/cmdline/CPU 拓扑/NUMA/大页）、`ethtool -S/-k/-g/-c` 与链路/队列、
`bpftool net/prog/map list` 及关键 map dump、**协议栈 UDS 诊断输出**（`show all/drop/flow/mirror`）、
SHM 统计快照、进程状态与 `pstack/gdb` 线程栈、配置 dump（toml + 环境变量 + 启动参数）、
TAP 30s 抓包（**AF_XDP 模式跳过**）、`dmesg` tail 300 与 systemd 日志。

## 6. 容灾：运维触发才回落，自动回落被禁止

[scripts/ops/failover.sh](../../zlstack/scripts/ops/failover.sh)（188 行）的目标写在头部：
「**故障触发后 30 秒内业务恢复对客户端响应 (SLA 兜底保活)**」，规范锚点是
`zldoc/1002/1002-04-observability-disaster-recovery-and-soak.md §Task 4.2`。

```bash
./scripts/ops/failover.sh --to-posix|-k    # 退化到 Linux 内核 POSIX 驱动
./scripts/ops/failover.sh --to-user|-u     # 自愈后切回 AF_XDP 用户态
./scripts/ops/failover.sh --status         # 当前驱动运行态与监听健康度
```

`--to-posix` 的四步：①`ip link set dev $IFACE xdp off`（把网卡还给内核）→
②`systemctl stop zlstack` + `pkill -TERM zlstackd`（兜底 `-9`）→
③切驱动并重启业务 → ④`check_port_ready` 以 `curl 127.0.0.1:$PORT` **或** `ss -lnt sport = :$PORT` 判定，30s 轮询，超时 `exit 1`。

这与 [07](07-backend-drivers.md) §1 的"后端 init 失败不自动回退"**不矛盾，而是配套**：
自动回落会让缺陷被静默掩盖，人工触发的回落是**有意识的降级 + 明确的 SLA 断言**。

> ⚠️ **`--to-posix` 在 systemd 部署下有一条真实断链**：第 3 步先 `export ZLWEBSERVER_DRIVER=kernel`，
> 再 `systemctl restart zlwebserver`——但 systemd 重启的进程用的是 unit 里的
> `Environment=ZLWEBSERVER_DRIVER=user`，**shell 里 export 的变量不会传进去**。
> 只有走到 `else` 分支（unit 未 enable，用 `nohup env ZLWEBSERVER_DRIVER=kernel ...`）才真正生效。
> 后果不是静默失败：此时 daemon 已停、App 仍以 user 档起来 → `check_port_ready` 30s 超时 → 脚本 `exit 1`。
> 登记于 [16](16-known-limitations.md) §6。

进程级泄漏兜底：`chaos_kill_test.sh`（`kill -9` 后验证级联清收，见 [06](06-end-to-end-flows.md) §6）、
`restart_clean.sh`（清 SHM/UDS 残骸）、`reproduce_idle_stall.sh` / `reproduce_idle_stall_heavy.sh`（空闲挂起复现，
对应 SOAK 红线"空闲 50 分钟后首包 RTT <5ms"）。

## 7. 周期任务与回归门禁（运维闭环的最后一段）

```text
scripts/zlstack-crontab → 0 2 * * * scripts/soak/nightly_cron.sh >> /var/log/zlstack-nightly-cron.log
```

`nightly_cron.sh`（112 行）串四步：`zig build test` → `nightly_soak.sh`（4h 阶梯 + 每分钟采样）→
`regression_gate.sh`（基线对比）→ 汇总归档到 `/tmp/zlstack-gates/nightly-YYYYMMDD/`；退出码 0 才算全绿。
⚠️ crontab 模板里**写的是绝对路径 `/root/work1/z-link-net/...`**（安装时需按实际 checkout 改）。

[scripts/gate/regression_gate.sh](../../zlstack/scripts/gate/regression_gate.sh)（312 行）读 `scripts/baseline.json`：

```json
"$schema": "zlstack-nightly-baseline-v1",
"source": "docs/dual-host-benchmark.md §19",
"backend": "af_xdp", "build_mode": "ReleaseFast", "app_count": 4, "generator_count": 2,
"thresholds": { "qps_regression_pct": 5.0, "p99_regression_pct": 20.0,
                "max_error_rate_pct": 1.0, "min_qps_absolute": 100 },
"lifecycle_invariants": { "live_must_be_zero": true, "close_pending_gc_must_be_zero": true,
                          "alloc_must_equal_destroy": true,
                          "backend_fallback_must_be_false": true, "backend_degraded_must_be_false": true },
"resource_drift_limits": { "rss_max_growth_pct": 40, "fd_max_drift": 200, "thread_max_drift": 8 }
```

三条要点：

1. **基线就是权威记录的一部分**：`levels` 里 5k/10k/20k/30k/50k 的 `qps=39411.08 / 41529.70 / 72794.64 / 63455.44 / 19540.68`
   与 §19 表格逐字相同——即 [14](14-performance-baseline.md) §8 那张表被机器可读化了。
   但注意 `note` 字段自己承认 **5k/10k 是 1-App、20k/30k/50k 是 4-App**（`"1-App baseline; 4-App expected higher"`），
   所以"QPS 下降 >5% 判回归"是在**混合口径序列**上做的比较。登记于 [16](16-known-limitations.md) §5。
2. `backend_fallback_must_be_false` / `backend_degraded_must_be_false` 被写成**不变量**——
   回落一旦发生，即使 QPS 达标也判回归。这正是 §6 那条"禁止自动回落"在门禁层的执行。
3. `rss_max_growth_pct = 40` 与 SOAK 方案的 `<10%` 红线**阈值不一致**（前者 nightly 宽松、后者长稳目标严格），
   引用时必须说明用的是哪一套。

`benchmark_long_stable.sh` / `benchmark_random_soak.sh` / `zlstack_random_soak.sh` /
`soak_48h_runner.sh`（684 行）是同一方向的四个不同强度入口；soak 的目标/实现二分见
[14](14-performance-baseline.md) §7。

## 8. 环境变量矩阵（以及"为什么这么多变量"）

优先级在代码里写死：`# 优先级：环境变量 > TOML 文件 > 默认值`（`zlstack/src/config.zig` L1291）。

关键机制在 `applyEnvFieldOverrides`（L1289–1300）：**不是逐个字段手写 if**，而是

```zig
inline for (std.meta.fields(Config)) |f| {         // 遍历 Config 全部字段
    const env_name = "ZLSTACK_" ++ 大写字段名;      // 128 字节栈缓冲拼名
    if (getEnv(env_name)) |v| { /* bool / u8 / u16 / u32 / enum / []const u8 分支解析 */ }
}
```

所以**任何 Config 标量字段都自动可被 `ZLSTACK_<FIELD>` 覆盖**，新增字段无需改 env 代码。
解析失败时若 `cfg.fail_fast` 为真 → `std.process.exit(1)`（又是 fail-closed，不猜默认值）。
`iface_ip/iface_mac/iface_netmask/iface_mtu/iface_gateway/iface_ipv6` 六个特殊分支额外置 `explicit_*` 标志，
用于区分"运维显式指定"与"探测得来"——但**只有五个真被读**：`load()` L1472/L1479–1483 的自动探测门控
只查 ip/mac/netmask/mtu/gateway，而 `explicit_iface_ipv6`（L229）置位后全仓零读取（[16](16-known-limitations.md) §3.13）。

值班常用（完整清单由 `scripts/lib/gen_config_reference.py` 生成到 `docs/CONFIG_REFERENCE.md`，
并由 ci_gate 阶段 9 校验新鲜度）：

| 变量 | 用途 |
|------|------|
| `ZLSTACK_CONFIG_FILE` | 配置文件路径，**默认 `zlstack.toml`（相对路径）**；不设时从 CWD 找（§9 的坑） |
| `ZLSTACK_CONFIG_STRICT` | 严格模式（未知键是否报错） |
| `ZLSTACK_BACKEND` | `tap\|af_xdp\|dpdk` 运行期选择（编译期由 `-Dbackend`，见 [13](13-build-test-gates.md) §3） |
| `ZLSTACK_IFACE` / `ZLSTACK_AF_XDP_IFACE` / `ZLSTACK_AF_XDP_REAL_IFACE` | 网卡名（三档语义不同，见 [07b](07b-backend-selection.md)） |
| `ZLSTACK_AF_XDP_QUEUE_COUNT` / `ZLSTACK_AF_XDP_QUEUE` | 队列数/基号；**门禁默认值也读它**（`benchmark_gate_lib.sh` 的 `${ZLSTACK_AF_XDP_QUEUE_COUNT:-4}`） |
| `ZLSTACK_AF_XDP_ZC_POLICY` | `require\|auto\|copy`；`require` 拒绝回落（[07b](07b-backend-selection.md) §4） |
| `ZLSTACK_IPC_PATH` / `ZLSTACK_MGMT_PATH` | 数据面与管理面 socket（systemd 改到 `/run/zlstack/`，§3.3） |
| `ZLSTACK_MAX_APPS` / `ZLSTACK_APP_SHARD_PROTOCOL_OWNER` / `ZLSTACK_PROCESSING_WORKERS` / `ZLSTACK_WORKERS` / `ZLSTACK_IO_CPU_BASE` / `ZLSTACK_AFFINITY` | 容量与绑核拓扑（多 App 扩展前置条件，[14](14-performance-baseline.md) §8） |
| `ZLSTACK_LEND_HIGH_WATERMARK` / `ZLSTACK_LEND_LOW_WATERMARK` / `ZLSTACK_AF_XDP_LEND_CHUNKS` | UMEM 借出水位（[05](05-shared-memory-dataplane.md)） |
| `ZLSTACK_PRESSURE_AWARE_REBALANCE` / `..._PRODUCTION_ENABLE` / `..._HEALTH_WINDOW_MS` | 压力感知再均衡（**默认关闭**，[16](16-known-limitations.md) §3） |
| `ZLWEBSERVER_DRIVER` | `user \| user-direct \| kernel \| posix`（默认 `user-direct`；unit 用 `user`） |
| `SUT_IP/SUT_PORT/SUT_IFACE/GEN1_IP/GEN2_IP/MGMT_IP` | 压测拓扑，来自 `scripts/benchmark.env`（仓库只提交 `.example`，`.gitignore` L27 排除实例） |
| `CI_GATE_MIN_TESTS` / `ZLSTACK_REQUIRE_DPDK` / `USE_ZLBENCH` / `CI_GATE_LOG_ROOT` | 门禁开关（[13](13-build-test-gates.md) §5） |

## 9. 仓库根目录的"未索引脚本"（高危，不在 `zlstack.sh` 覆盖面内）

`zlstack.sh` 只索引 `scripts/` 与 `tools/bench/`。以下**放在仓根**的脚本因此不受 `list --check` 保护：

| 脚本 | 形态 | 风险 |
|------|------|------|
| `zlstack/restart.sh` | 头注释自认「DPDK backend 简易调试」，`pkill -9 -f zlstackd/zlwebserver` + 硬编码 `/root/work1/...` 绝对路径 + `ZLSTACK_BACKEND=dpdk` | 与 systemd `Restart=always` 冲突；注释已提示「AF_XDP 生产链路请优先使用 `scripts/ops/start_af_xdp.sh restart [N]`」 |
| `zlstack/kill_high_mem.sh` | 死循环轮询 `ps -eo pid,rss,comm`，RSS 超阈值（**默认 20GB**）即 `kill -9`，**无任何进程排除名单** | 容量测试场景会误杀：`benchmark_conn_capacity.sh` 场景 A 的门禁允许每连接 RSS ≤512KB，131,072 连接的理论量级远超 20GB；`kill -9` 还会跳过 §3.1 的 30s 优雅退出窗口 |
| `zlwebserver/{run_bench,start_webserver,bench_af_xdp,bench_tap_vs_xdp}.sh` | 单机/模块级基准与拉起，路径同样硬编码 `/root/work1/...`；`bench_af_xdp.sh` 已改为参数化安全版（管理网卡护栏、隔离 pin 目录，见 [16](16-known-limitations.md) §6.5 已修复） | 其余脚本仍不受索引/门禁覆盖；**`ens18` 在基准拓扑里是 SUT 的管理网卡**（`dual-host-benchmark.md` §20：数据面 `ens16f1`、`ens18` = `192.168.2.149` 管理口），手工跑基准务必用 `--interface` 指定数据面网卡 |
| `zlstack/restart.sh` / `start_webserver.sh` 里的 `ZLSTACK_*` 组合 | 与 `zlstack.toml` 又构成第二份配置来源 | 与 §3.3 的驱动档位差异同源：手工脚本携带的 env 集合就是"事实配置"，但没有任何一致性检查 |

三条登记项统一收在 [16](16-known-limitations.md) §6；本页只描述现象与证据。

## 10. 值班速查（可直接抄）

```bash
# —— 上线前
cd /root/work1/z-link-net/zlstack
./scripts/diag/zlstack_doctor.sh                     # 6 类环境体检，按建议先修
sudo ./scripts/ops/install_systemd.sh               # 非 root 部署 + unit + sysctl
sudo systemctl start zlstack && sudo systemctl status zlstack
MGMT=/run/zlstack/zlstack-mgmt.sock             # systemd 路径与默认不同（§3.3）

# —— 冒烟
zlstack-cli -s $MGMT doctor
zlstack-cli -s $MGMT bpf-state                  # xdp_ports / xsks_map 是否已 pin
./scripts/joint_debug/http_probe.sh <SUT_IP> 8080 / /tmp/probe.out

# —— 异常
zlstack-cli -s $MGMT top
zlstack-cli -s $MGMT diag-drop ; zlstack-cli -s $MGMT ring-depth ; zlstack-cli -s $MGMT io-plane
zlstack-cli -s $MGMT log-level debug            # 临时提日志级别，不重启
sudo ./scripts/diag/collect_diagnostic.sh            # 9 类现场取证打包
sudo ./scripts/ops/restart_clean.sh                 # 清残存 SHM/UDS 后重启

# —— 容灾（人工触发，§6）
./scripts/ops/failover.sh --status
./scripts/ops/failover.sh --to-posix                # 注意 §6 的 systemd 断链
# 恢复：排查 → ./scripts/ops/failover.sh --to-user

# —— 回归
./scripts/gate/regression_gate.sh --soak-dir /tmp/zlstack-gates/nightly-YYYYMMDD
```

## 相关页面

- [07-驱动层统一抽象](07-backend-drivers.md)（后端 fail-closed 语义：为什么不自动回落）
- [07b-AF_XDP 与 DPDK 后端对比与选型](07b-backend-selection.md) §7（`start_af_xdp.sh` / `start_dpdk.sh` 逐条动作）
- [11-接入工具链：SDK 与 CLI](11-sdk-and-cli-toolchain.md)（24 条命令与 JSON/退出码契约）
- [14-性能基准与解读原则](14-performance-baseline.md)（`baseline.json` 的数字来源与阈值口径）
- [16-生态级已知限制与负面清单](16-known-limitations.md) §6（运维与部署缺陷登记）
- [17-安全边界与信任模型](17-security-boundaries.md) §4（unit 加固与"故意不启用"清单）
- [19-术语表与量化口径](19-glossary.md) §4（脚本/工具索引）

## 编写依据

- 入口与索引：`zlstack/scripts/zlstack.sh` L1–80（背景/约束/readme_entries/resolve_path/`list --check`）；
  `ls zlstack/scripts/*.sh *.py | wc -l` → 70；`grep -c '^## ' scripts/README.md` → 13、索引条目 80。
- systemd：`zlstack/scripts/zlstack.service.example`、`zlwebserver/scripts/zlwebserver.service.example` 全文；
  `zlstack/scripts/ops/install_systemd.sh` L1–8；`scripts/sysctl/90-zlstack.conf` 全文；
  `zlbench/scripts/systemd/{zlbench-ui,zlbench-agent}.service`、`zlbench/scripts/install_zlbench_units.sh` L22–112。
- 启停：`zlstack/scripts/ops/start_af_xdp.sh` L469–474（build/start/stop/restart/status）与 `status_all`；
  `restart_clean.sh` 头注释；`zlwebserver/src/main.zig` L546–556（驱动档位取值与默认）；
  `zlstack/src/config.zig` L12（`DEFAULT_MGMT_PATH`）、L202–204、`zlstack.toml` L40；
  `zlstack-cli/src/main.zig` L21、L27–31（`DEFAULT_SOCK_CANDIDATES`）与 `resolveSockPath`。
- 自检与取证：`zlstack/scripts/diag/zlstack_doctor.sh` 头 14 行（6 类）、`collect_diagnostic.sh` 头 12 行（9 类）、
  `scripts/joint_debug/http_probe.sh`、`verify_rss_distribution.sh`、`verify_ipv6_dualstack.sh`、`host_numa_diagnose.sh`。
- 容灾：`zlstack/scripts/ops/failover.sh` L1–60（用法/锚定规范/SLA）、L64–135（`check_port_ready` 与四步、
  `export ZLWEBSERVER_DRIVER=kernel` 与 `systemctl restart` 的顺序）。
- 周期任务：`scripts/zlstack-crontab`、`nightly_cron.sh` 头 12 行、`regression_gate.sh` 头 14 行与退出码、
  `scripts/baseline.json` 全文（schema/source/thresholds/invariants/drift_limits + 5 档 levels 值）。
- 配置机制：`zlstack/src/config.zig` L820（strict）、L1176–1262（显式 env 分支清单）、L1289–1300（`inline for` 通用覆盖）、
  L1262（`ZLSTACK_CONFIG_FILE` 默认 `zlstack.toml`）；`grep -rhoE 'ZLSTACK_[A-Z0-9_]+' zlstack/src --include=*.zig | sort -u`。
- 根目录脚本：`zlstack/restart.sh` L1–20、`zlstack/kill_high_mem.sh` L1–40（默认 20GB、`kill -9`、无排除）、
  `zlwebserver/bench_af_xdp.sh`（2026-12-21 已重写修复，原 L12 `IFACE="ens18"`）、`zlwebserver/start_webserver.sh` L1–25、
  `dual-host-benchmark.md` §20 网卡角色（数据面 `ens16f1` / 管理面 `ens18`=192.168.2.149）。
