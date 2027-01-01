# 17 安全边界与信任模型

> **文档状态：CURRENT（2026-12-31 源码核查；WAF/peer passthrough 已按 v2 IPv4+IPv6 收口）**
> 本页只写**跨仓的信任边界**：谁被假定不可信、每个监听点实际做了什么校验、哪些"防御"其实默认不生效。
> 结论先行：**生态对"本机内其他进程"的防御是实的，对"网络对端"的防御有一半是形式存在的。**
> 单仓的漏洞登记以各自 wiki 安全页为准；跨仓缺项统一进 [16](16-known-limitations.md)。

## 1. 信任模型：三条边界

| 边界 | 谁在另一侧 | 假定 | 实际护栏 |
|------|-----------|------|----------|
| **A. daemon ↔ App**（数据面 UDS + SHM） | 同机应用进程（可能是别的租户/被攻破的业务进程） | **部分不信任**：需证明"你是同一个属主" | `SO_PEERCRED` 同 UID 鉴权；共享内存 per-app 隔离 + 越权检测 + claimant 回收（[05](05-shared-memory-dataplane.md)、[06](06-end-to-end-flows.md) §6） |
| **B. daemon ↔ 运维/CLI**（管理面 UDS + Prometheus TCP） | 同机运维账号 / 监控采集器 | **依赖文件系统权限**，协议层无鉴权 | `RuntimeDirectoryMode=0750` + 属主 `zlstack`；Prometheus 默认绑 `127.0.0.1` |
| **C. App ↔ 网络对端**（HTTP/H1/H2/H3/TLS） | 互联网客户端 | **完全不信任** | 解析器长度校验、路径遍历阻断、413/502 fail-closed、可选 guard/firewall、引擎侧 SYN 防护 |

> 关键：这三条边界的实现**不在同一层**。A/B 在 zlstack daemon，C 的上半段在 zlwebserver、下半段在 zlink 引擎。
> 所以"zlstack 安全吗"这个问题没有单一答案，必须逐边界看。

## 2. 暴露面清单（可复现）

| 监听点 | 代码位置 | 默认绑定/路径 | 对端校验 | 备注 |
|--------|----------|----------------|----------|------|
| 数据面 IPC | `zlstack/src/ipc/uds/server.zig` | 开发态 `/var/run/zlstack-mgmt.sock`（`config.zig` L12）；unit 覆盖为 `/run/zlstack/zlstack.sock` | ✅ `authenticatePeer`（同 UID） | App 注册/绑定/accept 的唯一入口 |
| 管理面 IPC | `zlstack/src/observability/mgmt_server.zig`（**1,190 行**） | `ZLSTACK_MGMT_PATH`（unit：`/run/zlstack/zlstack-mgmt.sock`；默认 `/var/run/zlstack-mgmt.sock`） | ❌ **无**（全文 grep 无 `SO_PEERCRED`/uid/chmod/token） | 靠目录权限 0750 + 属主；见 §4 |
| Prometheus | 同文件 `listenTcpOn` | `prometheus_bind="127.0.0.1"`、`prometheus_port=9100`、`prometheus_enabled=true`（`config.zig` L101/104/106） | ❌ 无认证 | **绑定即回环**；`&& !builtin.is_test` 使测试进程不开 TCP；端口占用 fail-closed 不换端口 |
| zlbench UI | `zlbench/src/webui/webui.zig` | `127.0.0.1:8091` | 非回环绑定且未设 `ZLBENCH_API_TOKEN` 时打印 `[WARN]` 并继续启动（2026-12 起由 fail-closed 改为告警放行） | 暴露到不可信网络时 REST API 无鉴权；必须显式配 token 或只绑回环 |
| zlbench agent | `zlbench/src/agent/agent.zig` | `127.0.0.1:9091` | 同上（未设 token 时 `[WARN]` 放行）+ `ZLBENCH_TARGET_ALLOWLIST` 约束下发目标 | SSRF/元数据端点判定见 §6.3 |
| zlwebserver | `zlwebserver/src/main.zig` | `port=8080`（+ TLS/H3） | 边界 C，见 §6 | 无管理面 |

```bash
# 复现：确认三个 TCP 监听（预期只有 9100 回环）
ss -ltnp | grep -E ':(9100|8080|8091|9091)\b'
# 复现：确认管理面确实没有对端校验
grep -cE 'PEERCRED|getuid|chmod|token' zlstack/src/observability/mgmt_server.zig   # → 0
```

## 3. 数据面鉴权：实现是对的，注释是错的

`zlstack/src/ipc/uds/server.zig` L119–150：

```zig
/// 安全策略：仅允许同 UID 进程连接（root 可连任意）
fn authenticatePeer(fd: i32) bool {
    ... getsockopt(SO_PEERCRED) ...            // 取不到即 return false（注释：rejecting）
    const my_uid = std.os.linux.getuid();
    if (cred.uid != my_uid) { ...reject...; return false; }   // ← 无 root 例外分支
    return true;
}
```

两点必须写清楚：

1. **注释与实现不一致**：文档注释宣称"root 可连任意"，但函数体里没有任何 `cred.uid == 0` 的放行分支。
   实际行为是**严格同 UID**——以 daemon 自身 euid 为基准。这意味着 root 客户端连非 root daemon 也会被拒。
   取态是收紧而非放松，不构成漏洞，但**会误导接入方**（照着注释排障会得出错误结论）。
2. **它只有一个调用点**：`grep -rn authenticatePeer zlstack/src/` → 仅 L237，即**数据面 accept**。
   管理面（§4）没有复用它——这才是真正的边界缺口，而不是注释错误。
   两者均登记于 [16](16-known-limitations.md) §3.12（注释误导）与 §6.9（管理面未复用）。

## 4. 管理面：无协议鉴权 + 无路径对齐

`mgmt_server.zig` 的 `runServer()` 直接 `os_compat.net.listenUnix(cfg.mgmt_path)` 后进入命令分发
（`mgmt_writer.zig` 落统计、`zlink_probe.zig` 取引擎探针计数）。安全完全依赖：

- socket 文件所在目录 `RuntimeDirectory=zlstack` + `RuntimeDirectoryMode=0750` + `User=zlstack`；
- 同机其他非 `zlstack` 用户**打不开**该目录。

由此产生两个后果，都属于运维必读：

| 后果 | 事实 | 影响 |
|------|------|------|
| **谁能连，谁能干什么没有分级** | 拿到 `zlstack` 属主身份的进程即可执行全部 **25 个 CLI 子命令**（含 `log set-level`、`dump-parse`、`mirror`、`sysctl set`） | 无 RBAC、无二次确认；监控采集器与运维账号共享同一信任等级 |
| **CLI 默认找不到管理面** | `zlstack-cli/src/main.zig` 只自动连接 `contract.paths.mgmt`（`/var/run/zlstack-mgmt.sock`），**不含 unit 使用的 `/run/zlstack/` 路径** | systemd 部署下必须显式 `-s` |

> `/tmp/zlstack.sock` 兼容候选已删除；`/tmp` 仍是本地提权与 socket 抢占的经典位置
> （unit 明确**没开** `PrivateTmp`，理由写在注释里：`/tmp/zlstack.diag` 需外部可见）。
> 生产部署仍应确认 `/tmp` 下没有残留 socket。登记于 [16](16-known-limitations.md) §6。

## 5. 最小权限：一份"故意不启用"清单反而是正面证据

[scripts/zlstack.service.example](../../zlstack/scripts/zlstack.service.example) 非 root 运行，靠 7 项 capability 补足：

```ini
User=zlstack
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_RAW CAP_BPF CAP_PERFMON CAP_SYS_ADMIN CAP_IPC_LOCK CAP_SYS_RESOURCE
```

`CAP_SYS_ADMIN` **只**用于 `ExecStartPre=+` 的 bpffs mount/pin（`+` 前缀＝该步以 root 跑，主进程仍是 `zlstack`）。

unit 明文列出了**故意不启用**的三项及原因——这份清单的价值在于它证明加固是有意识取舍，不是遗漏：

| 未启用项 | unit 给出的原因 |
|----------|----------------|
| `ProtectKernelTunables` | XDP/ethtool 需要写 `/sys` |
| `PrivateDevices` | 网卡设备与大页访问 |
| `PrivateTmp` | `/tmp/zlstack.diag` 需外部可见（§4 的代价来源） |

对照样本 `zlwebserver.service`：**零 capability**（注释原文「应用层通过 UDS + SHM 访问数据面，不需要任何网络管理能力」），
且额外开 `ProtectKernelTunables=true`、`PrivateTmp=true`、`RestrictAddressFamilies` 去掉 `AF_PACKET`。

zlbench 侧两条纪律同样值得抄进任何项目（`scripts/systemd/` 注释原文）：

```text
# 绑定与 token 一律来自 env 文件，绝不写在 ExecStart 上（ps / systemctl show 可读）
# 默认回环：对外监听必须显式改 ZLBENCH_UI_HOST 并配 ZLBENCH_API_TOKEN，
# 否则进程自身 fail-closed 起不来（策略只实现一次，单元不复制它）
```

## 6. 边界 C：应用输入面（zlwebserver + zlink）

### 6.1 已固化的输入面纪律

| 面 | 实现 | 回归测试 |
|----|------|----------|
| 静态文件路径遍历 | `handler/static.zig` L102 注释：「阻断如 `GET /../../etc/passwd` 越出 root 读取任意文件」 | L426 `test "StaticHandler blocks path traversal (P1-1 regression)"`（`ctx.path = "/../../../../etc/passwd"`）；`router/router_gen.zig` L238 `test "static fallback still 404s missing and traversal paths"`（`/../zlwebserver.toml`） |
| 请求体上限 | `max_body_bytes` 默认 **1 MiB**（`core/config.zig` L148）；H1 `parser_gen.zig` L62 → `error.RequestTooLarge`；H2 `protocol/http2/session.zig` L627–628 **沿用同一值** | `pipeline/pipeline.zig` L377 明确回 `HTTP/1.1 413 Payload Too Large` + `Connection: close`（不是静默截断） |
| 配置热更新 | `main.zig` L411–412 热重载 `guard`/`firewall`/`max_body_bytes` 并打 `[CONFIG] hot reload applied:` 事实行 | — |
| 拒绝响应不破坏协议 | `firewall.reject()`：H2/TLS 不能安全插入 HTTP/1 文本（会破坏二进制帧/加密边界）→ **直接关连接**；H1 才回 403 | — |

> 最后一条是容易忽略的正确取态：**宁可断连，也不在加密/二进制流里塞明文**。

### 6.2 DoS 防护：热路径上真的生效的那部分，和没人调用的那部分

`zlink/src/core/dos_protection.zig`（326 行）由引擎实例化（`engine.zig` L200、`engine_init.zig` L203 `DosProtector.init(.{})`）。消费实况：

| 能力 | 消费点 | 状态 |
|------|--------|------|
| SYN 速率 + 半开连接上限 | `core/tcp/engine_tcp.zig` L1835 `if (!self.dos_protector.allowSyn(...))`、L1841 `incrementHalfOpen()`、L2257/L2383 `decrementHalfOpen()` | ✅ **在热路径上**；`allowSyn` 内含半开超时衰减（注释：「防止无状态 SYN 攻击导致永久锁死」） |
| SYN Cookie | `core/tcp/tcp_syn_cookie_handler.zig`（256 行，算法在 `l4/tcp/tcp_syn_cookie.zig`） | ✅ 真实现，v4/v6 都有 `verify` |
| UDP / ICMP 速率限制 | `engine.zig` 的 `handleUdpRx` / `handleIcmpv4Rx` / `handleIcmpv6Rx` 解包前检查 `allowUdp`/`allowIcmp`，超限计入 `udp_dropped_dos_rate_limit`/`icmp_dropped_dos_rate_limit`（可由 `enable_*_limit` 关闭） | ✅ 已接线（2026-12-21） |
| `max_connections_per_ip`、`enable_syn_cookie` | 每 IP 计数在 SYN Cookie 建连路径登记并在 `releaseSessionTcpBuffers` 释放；`enable_syn_cookie=false` 时监听器 SYN/cookie 分支拒绝新连接并计数 | ✅ 已接线（2026-12-21） |
| 阈值可调性 | `zlink.Config.dos` 由 `engine_init` 注入；zlstack `[zlink] dos_max_*`/`dos_enable_*` 经 `runtime/core/dos_mapping.zig` 映射并进入 `CONFIG_REFERENCE.md` | ✅ 配置可调（重启生效；未纳入 mgmt sysctl） |

> 上表后三行登记于 [16](16-known-limitations.md) §3.10（零调用方法/死字段）与 §3.11（不可调）。

### 6.3 发压端自身的防护（zlbench 是被滥用最危险的一类工具）

`zlbench/src/security/guard.zig`：`Verdict = enum { allowed, bad_scheme, metadata_endpoint, not_allowlisted }`——
**显式把云元数据端点列为独立拒绝类别**（挡 SSRF 打 `169.254.169.254` 这条路）。
`allowlistAllows` 在 allowlist 为空时 `return true`（默认不限制），因此 agent 启动时**必须打印这行**：

```text
Security:           target allowlist: OFF (set ZLBENCH_TARGET_ALLOWLIST to restrict dispatch targets)
```

即"未配置"这件事本身必须对用户可见。这是 [13](13-build-test-gates.md) §5.3 那种"先让状态可见"审美在安全面的复现。

## 7. P0：仓库里躺着一份 TLS 私钥

```bash
git -C zlwebserver ls-files certs            # → certs/server.crt  certs/server.key
git -C zlwebserver check-ignore certs/server.key   # → 无输出（没有被忽略）
git -C zlwebserver ls-files -s certs/        # → 100644 ... certs/server.key
head -c 28 zlwebserver/certs/server.key      # → -----BEGIN PRIVATE KEY-----
openssl x509 -in zlwebserver/certs/server.crt -noout -subject -dates
#   subject=CN = 192.168.2.148（自签，issuer 同名），notBefore Sep 18 2026 → notAfter Sep 18 2027
```

`zlwebserver.toml` L45–46 正指向这两个文件，入库提交为 `347f5c9`（"feat: add TLS 1.3 support..."）。

必须这样读这条事实：**它是自签测试证书，不是生产密钥泄露**——但"测试私钥随仓库分发"会让任何按仓库直起的实例
默认带着可预测凭据上线，且 `CN=192.168.2.148` 还泄露内网拓扑。修法按顺序：`git rm --cached certs/server.key` +
`.gitignore` 补 `certs/*.key` + 启动时若检测到"随仓默认 key 未替换"则 fail-closed 拒绝起 TLS（与 [13](13-build-test-gates.md) 一致的取态）。
登记于 [16](16-known-limitations.md) §6.8，并列入 [16](16-known-limitations.md) §10 修复优先级第 1 条。

## 8. 最被低估的断层：零拷贝后端上，IP 黑名单防御形式存在、实质失效

> **2026-12-21 状态更新**：跨四仓 Stage 2 已落地（`NEG_CAP_PEER_PASSTHROUGH_V2` = bit36，
> `MAX_IPC_RECORD_BYTES=2048`，AcceptConn/Batch 与控制环 `AppAcceptEntry` 透传 IPv4 + generation）。
> 新 daemon + 新 zlwebserver 在 zlstack 后端已能按真实 IPv4 执行 `[firewall]` 黑名单；
> 旧 daemon 协商降级为 `peer_known=false`（按 `unknown_peer` 策略处理）；IPv4 与 IPv6 均由 accept/控制环透传并缓存。
> 以下保留原缺陷取证链作为回归背景，不再代表当前主路径。

这是本页最重要的一节，因为它是**跨四仓**的组合缺陷，任何单仓 review 都看不出。

```zig
// zlcore/src/backends/zlstack/socket.zig L52–58
/// 一期桩：zlstack（AF_XDP 用户态栈）后端暂未透传对端地址——需 daemon + ABI v2
/// 供数（见 zlstack/docs/waf-peer-passthrough-abii-plan.md）。返回 null → WAF 按"身份未知"放行，
/// 不误杀。posix 后端则返回真实 IPv4。
pub fn peerAddr(_: u64) ?socket_traits.PeerAddr {
    return null;
}
```

```zig
// zlwebserver/src/filter/firewall.zig L84–85
pub fn allowPeer(self: *Firewall, ip4: u32, known: bool) bool {
    if (!known) return true; // 身份未知 → 不误杀
```

组合后果，按证据逐段：

| 环节 | 事实 |
|------|------|
| trait 层 | `zlcore/src/traits/socket.zig` L23 明确把 `peerAddr` 排除在 `isSocketApi` 最小契约外（23 项不含它），L24 要求应用 `@hasDecl` 守卫调用 |
| posix 后端 | `impl/posix/socket.zig` L463–471 `getpeername` → **真实 IPv4**（一期仅 `AF_INET`） |
| zlstack 后端 | **已修复（IPv4+IPv6）**：daemon 经 AcceptConn/AcceptBatch/控制环填充 `peer_ip4/peer_ip6/port/family/generation`，`zlcore peerAddr()` 返回缓存；仅旧 daemon 为 `null` |
| 应用层 | 当前默认 `unknown_peer="reject"`；`peer_known=false` 时按该策略处理；已知 IPv4 按真实来源做黑名单/限流 |
| **净效果** | 新 daemon 下 zlstack 后端 IPv4/IPv6 TCP 连接均按 `[firewall]` 黑名单/限流拦截；旧 daemon 仍无身份（按 `unknown_peer` 策略），安全验证需覆盖版本矩阵 |

两个限定条件也不能漏：

1. `guard`/`firewall` **默认都是 `enabled=false`**（`core/config.zig` L93/L107，注释「全部 fail-safe 默认，**默认关闭**」「未配置 `[guard]` 段时行为与接线前完全一致（零影响）」）。
   所以问题不是"开了防御却漏"，而是"开了也没用"——后者更容易被误判为已加固。
   `guard.zig` 头部还记录了一个同类前科：**「P1 修复：`TokenBucketFilter` 此前造而未装（无任何调用点）」**，
   修复后才由 H1/H2/H3 三条路径共享同一个进程级令牌桶（per-IP 4096 槽、全原子无锁）。
2. **UDP/H3 入向其实已带源**（`UdpDatagramView.remote_ip/remote_port`），缺的**只有 TCP accept 路径**。
   根因与取证链写死在 zlstack/docs/waf-peer-passthrough-abii-plan.md（`zlstack/docs/waf-peer-passthrough-abii-plan.md` 当前工作树缺失），
   该文档记录 Stage 2/3 已落地（2026-12-21）：ABI bit36 + 4096 记录长度 + IPv4/IPv6/generation 透传；旧 daemon 兼容降级。

> 若当前需要在 zlstack 后端上做 IP 级防护，唯一有效的位置是**网卡/交换侧**（或回到 posix 后端）；
> 应用层配置在此路径上不具备该能力。登记于 [16](16-known-limitations.md) §2.10，并在 [16](16-known-limitations.md) §8 矩阵中单独占一行（全表唯一"某一列可为 null"的行）。

## 9. 上线前安全自检（按本页事实推导，非新增主张）

```bash
# 1) 只暴露了预期的端口？
ss -ltnp | grep -E ':(9100|8080|8443|9443|8091|9091)\b'
# 2) 管理面 socket 目录权限仍是 0750 且属主 zlstack？
systemctl show -p RuntimeDirectory -p RuntimeDirectoryMode -p User zlstack
ls -ld /run/zlstack
# 3) CLI 走的是 unit 路径而不是 /tmp 残留？（两处都要有，且 /tmp 那个不该存在）
ls -l /run/zlstack/zlstack-mgmt.sock 2>&1
# 4) TLS 私钥不是仓库里那份？
sha256sum zlwebserver/certs/server.key   # 与 git 版本比对
# 5) 后端档位与驱动档位是否与性能数据口径一致？（安全之外的口径纪律，见 14/15 页）
grep -E '^\s*backend' zlstack/zlstack.toml
systemctl show -p Environment zlwebserver | tr ' ' '\n' | grep DRIVER
```

第 5 步看似与 Security 无关，但它决定"你测的那台是不是你在防的那台"——
`user` 与 `user-direct`、`af_xdp` 与 `posix` 之间，防火墙有效性（§8）和性能结论（[14](14-performance-baseline.md) §6）都会分叉。

## 10. 编写依据

| 主张 | 源码坐标 |
|------|----------|
| 数据面同 UID 鉴权、注释含"root 可连任意"、唯一调用点 L237 | `zlstack/src/ipc/uds/server.zig` L119–150、L237 |
| 管理面无对端校验、Prometheus 回环绑定与 fail-closed 不换端口 | `zlstack/src/observability/mgmt_server.zig`（`runServer`/`listenUnix`/`listenTcpOn`；`grep -cE 'PEERCRED\|getuid\|chmod\|token'` → 0）；`zlstack/src/config.zig` L101/L104/L106；`zlstack.toml` L321–325 |
| `MALLOC_ARENA_MAX`、capability 七项、三项"故意不启用"、App 零 capability | `zlstack/scripts/zlstack.service.example`、`zlwebserver/scripts/zlwebserver.service.example` |
| CLI 三个候选路径不含 unit 路径 | `zlstack-cli/src/main.zig` L21、L27–31 |
| zlbench 非回环绑定强制 token、allowlist OFF 可见化、元数据端点独立拒类 | `zlbench/src/agent/agent.zig` L153–170、L243–247；`zlbench/src/webui/webui.zig` L35；`zlbench/src/cli.zig` L265；`zlbench/src/security/guard.zig` L9–30、L109–139 |
| 路径遍历阻断与回归测试、413、H2 共用上限、热重载、拒绝响应取舍 | `zlwebserver/src/handler/static.zig` L102、L426、L438；`router/router_gen.zig` L238、L254；`protocol/http1/parser_gen.zig` L7–8、L62；`protocol/http2/session.zig` L627–628；`pipeline/pipeline.zig` L377、L524；`src/main.zig` L178、L411–412；`src/core/config.zig` L148 |
| DoS 防护消费/未消费实况 | `zlink/src/core/dos_protection.zig` L14–55、L122–159；`zlink/src/core/engine.zig` L200、L377–384；`engine_init.zig` L203；`core/tcp/engine_tcp.zig` L1835–1841、L2257、L2383；`core/tcp/tcp_syn_cookie_handler.zig`；`l4/tcp/tcp_syn_cookie.zig` L22–105；全仓 `grep max_connections_per_ip\|enable_syn_cookie\|allowUdp\|allowIcmp` 结果（仅定义行/仅内部） |
| `peerAddr` 双后端分叉与"身份未知→放行"链 | `zlcore/src/traits/socket.zig` L21–24；`zlcore/src/impl/posix/socket.zig` L463–471；`zlcore/src/backends/zlstack/socket.zig` L52–58；`zlwebserver/src/filter/firewall.zig` L1–16、L84–97、L105–120；`src/core/config.zig` L89–110；`zlwebserver/src/protocol/http3/adapter.zig` L94–96；`zlstack/docs/waf-peer-passthrough-abii-plan.md` 状态行与 §1 取证表 |
| guard 曾"造而未装"的历史与三路径共享桶 | `zlwebserver/src/filter/guard.zig` L1–26 |
| 私钥随仓库分发 | `git -C zlwebserver ls-files -s certs/`、`check-ignore`（无输出）、`openssl x509` 输出；`zlwebserver.toml` L45–46；提交 `347f5c9` |
| `zlstack-cli stats` 子参数当场裁决 | `zlstack-cli/src/main.zig` L604–607、L1366–1385（注释「静默忽略等于让调用方以为条件已生效」） |

## 相关页面

- [03-ABI 契约](03-abi-contract.md) / [04-控制面与 IPC](04-control-plane-ipc.md)：同 UID 信任边界的接口面
- [09-zlcore 双后端契约](09-zlcore-dual-backend.md)：`peerAddr` 为何被列为“可选能力”（§8 根因）
- [10-上层应用](10-applications.md)：zlwebserver 的输入面、后端档位，以及 zlquic 的接入边界
- [12-zlbench 压测体系](12-zlbench-verification.md)：非回环绑定强制 token 的完整门禁上下文
- [15-运维 Runbook](15-operations-runbook.md)：unit 加固项与“故意不启用三项”的操作侧
- [16-已知限制清单](16-known-limitations.md)：本页条目的登记全集（§2.10、§3.10–§3.12、§6.8–§6.9）
- [20-配置项接线全表](20-configuration-wiring.md)：默认关闭项、零消费字段与运行时调参断链
