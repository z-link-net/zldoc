# 10 应用接入：zlwebserver 与 zlquic

> **文档状态：CURRENT（2026-12-31 源码核查）**
> 本页写 zlwebserver 如何经 zlcore 接入 HTTP/QUIC，以及 zlquic 的 provider 注入边界。
> 关键依赖事实：`zlwebserver` 只依赖 `zlcore`；`zlcore` 依赖并引用 `zlquic`；`zlquic` 不依赖 `zlcore`。
> 单项目内部细节以各自 wiki 为准（[zlwebserver](../../zlwebserver/docs/wiki/Home.md)、[zlquic](../../zlquic/docs/wiki/00-Home.md)）。

## 1. zlwebserver 的驱动选择：comptime 门 + 运行期档位

[main.zig](../../zlwebserver/src/main.zig) L529–561：

```zig
if (comptime build_options.enable_zlstack) {
    const driver = envValue("ZLWEBSERVER_DRIVER") orelse "user-direct";
    if      (driver == "user")        mainWithNet(..., decouple_mod.DecoupledSocketAdapter);
    else if (driver == "user-direct") mainWithNet(..., @import("zlcore").impl.socket);   // 默认
    else if (driver == "kernel" or "posix") mainWithNet(..., @import("zlcore").impl.posix_socket);
    else { log.err("allowed: 'user','user-direct','kernel'"); return error.InvalidDriver; }   // fail-closed
} else {
    mainWithNet(..., @import("zlcore").impl.posix_socket);
}
```

| 档位 | 绑定的 `Net` | 性质 |
|------|--------------|------|
| `user-direct`（默认） | `zlcore.impl.socket` | 直接吃门面；`-Denable-zlstack=true` 时它就是 zlstack 后端 |
| `user` | `DecoupledSocketAdapter` | 解耦适配层（有独立 deinit：`globalDeinit`，L520–524） |
| `kernel` / `posix` | `zlcore.impl.posix_socket` | **容灾路径**，日志原文「启动 Linux 内核 POSIX 容灾协议栈驱动」 |
| 其它值 | — | 立即 `error.InvalidDriver`，不猜 |

关键点：

- `mainWithNet` 的参数 `Net` 是**comptime 类型参数**，`Worker(Net)` 也是泛型
  （`worker_mod.Worker(Net)`，见同文件测试 L574）——单态化一直穿透到应用层 Worker，
  不存在运行期虚表分发。
- 因此「运行期换驱动」的前提是**二进制里同时编入了多条路径**（`enable_zlstack=true` 时才有选择权）。
  `-Denable-zlstack=false` 编出来的二进制只认 posix，`ZLWEBSERVER_DRIVER` 无效。
- 这与 zlstack daemon 侧「后端 init 失败即 exit，不自动回退」（[07](07-backend-drivers.md) §1）是两码事：
  **容灾发生在应用侧、由环境变量显式选择**，没有任何隐式降级。

## 2. 构建选项矩阵

[build.zig](../../zlwebserver/build.zig) L7–30：

| 选项 | 默认 | 含义 |
|------|------|------|
| `-Denable-zlstack` | **`true`** | 是否编入用户态栈驱动（根工作区 `-Dweb-zlstack` 转发项） |
| `-Dhttp1` | `true` | HTTP/1.1 + TCP |
| `-Dhttp2` | `true` | HTTP/2 |
| `-Dhttp3` | `true` | HTTP/3 + QUIC（根工作区 `-Dweb-http3`） |
| `-Dtrace` | `optimize == .Debug` | 事件追踪基础设施 |

四个协议开关都是 comptime：关掉即整条代码路径不进二进制。
`http3=false` 时 `setAltSvcPort` 等接线不生成（main.zig L180–182）。

## 3. 分层与目录

```text
src/
├── main.zig            启动 / 驱动选择 / worker 编排 / 优雅退出
├── core/               http_types 等基础类型
├── router/             路由（含 router_gen 生成式路由）
├── pipeline/           context / pipeline / state —— 请求处理管线与连接状态机
├── handler/            业务处理
├── protocol/           http1 | http2 | http3 | tls
├── filter/             access_log / guard / firewall / metrics / rate_limit / plugins
├── observability/      指标与导出
├── comptime/           编译期工具
├── tools/              辅助可执行程序
├── utils/
└── build_options_witness.zig   根选项抵达见证（见 02 §3.1）
```

三个方向性事实：

1. zlwebserver **不含任何网卡/TCP 状态机代码**：网络 API 入口只有 `@import("zlcore")`（[02](02-architecture-and-dependencies.md) §1）。
2. zlwebserver **不 `@import("zlstack")`、不含 `extern fn`**；2026-12 起 `build.zig.zon` 也只依赖
   `zlcore`，**不再直接 `linkLibrary` zlstack/zlquic**（[01](01-ecosystem-map.md) §2、[02](02-architecture-and-dependencies.md) §2）。
3. IPC socket 路径按后端分叉：`enable_zlstack` 时用 `/var/run/zlstack`，否则 `/var/run/zlwebserver`
   （`main.zig` 的 `comptime` 分支）。

## 4. 监听：能力探测而非硬绑定

main.zig L336–372：

```zig
if (comptime @hasDecl(Net, "listenOnAllShards")) {
    _ = Net.listenOnAllShards(cfg.port) ...        // 广播到所有 processing shard
    if (tls enabled) _ = Net.listenOnAllShards(cfg.tls.port)
} else {
    // Net 没有 listenOnAllShards → 退回 Net.listen(port)
}
```

`@hasDecl` 让同一份应用代码在「有分片概念的后端」与「没有的后端」上都能编译，
且这条能力探测本身是 comptime 的（零运行期开销）。
`listenOnAllShards` 对应 IPC 消息类型 8 `bind_port_all`（[04](04-control-plane-ipc.md) §2.1）。

## 5. 连接 → worker 的路由（带断言的真实语义）

main.zig L563–566 的内联测试直接写出规则：

```zig
test "accepted conn should route to worker by direct routing or decouple" {
    expectEqual(if (enable_zlstack) 0 else 1, targetWorkerForAcceptedConn(6,          1, 4));
    expectEqual(if (enable_zlstack) 0 else 2, targetWorkerForAcceptedConn(1<<48 | 6,  2, 4));
}
```

含义：句柄 `1<<48 | 6` 的低 48 位是 `local_id=6`、bit 48+ 是 shard index = 2（[03](03-abi-contract.md) §4）。
在 zlstack 后端上，accept 出的连接**已经归属于某个 shard**，因此目标 worker 由句柄决定（此处为 0）；
posix 后端则按传入的 worker 提示路由（1、2）。把这条写成测试，是为了防止有人在应用层「顺手取模」破坏亲和性。

## 6. zlquic：三个 provider 的注入模型

[lib.zig](../../zlquic/src/lib.zig) L3–11 逐行标注归属：

| 接口 | 定义方 | 实现方 | 备注 |
|------|--------|--------|------|
| `crypto_provider` | zlquic | **zlcore** | 「由 zlcore 实现，注入到 zlquic」；zlcore 侧唯一实现位置 [impl/quic/quic_crypto.zig](../../zlcore/src/impl/quic/quic_crypto.zig) |
| `transport_provider` | zlquic | **zlcore** | 同文件 L4–7 注释：「zlquic 不直接依赖 `zlcore.protocols.udp`，通过此接口抽象底层 UDP 操作」；`UdpHandle = u64`，注释写明「与 posix fd 及 zlstack handle 统一」 |
| `tls_provider` | zlquic | **zlcore** | TLS 握手能力注入 |

三个文件的「依赖方向」注释都是同一句话：`zlcore ──引用──▶ zlquic`。
这解释了 [02](02-architecture-and-dependencies.md) §2 里 `zlcore → zlquic` 这条边的真实语义——
**被依赖方定义接口、依赖方提供实现**（依赖倒置），不是 zlquic 需要 zlcore。

引擎层（2026-12 现状）：

```text
src/engine/native/{engine,connection,connection_flow,connection_mtu,connection_migration,frame,
                  connection_handshake,connection_ingress,congestion,recovery,h3_adapter,h3_tunnel,...}.zig  ← 默认引擎
src/engine/ngtcp2/{engine.zig, crypto.zig, binding.zig, callbacks.zig, h3_support.zig}                       ← 可选 hybrid
src/quic/{connection.zig, stream.zig}
src/http3/{server.zig, client.zig, upstream_client.zig, qpack.zig, qpack_dyn.zig, huffman.zig}
```

- **默认 `-Dengine=native`**：纯 Zig、零 C 依赖，不链接 ngtcp2、不引用 C 头文件（[build.zig](../../zlquic/build.zig) 的 `engine` 选项默认值）。
- `-Dengine=hybrid` 才链接 **libngtcp2**（不链接 OpenSSL）；头文件目录解析优先级为
  `-Dngtcp2-includedir` → `pkg-config libngtcp2`；hybrid 扩展 `h3_support.zig` 对齐 native 的 HTTP/3 扩展能力。
- native 引擎只处理 **QUIC v1**；不支持 QUIC v2/draft 与 DATAGRAM（RFC 9221）。**0-RTT / early data 已实现**
  （服务端 native + hybrid/ngtcp2；native 内置客户端已接入，`h3://` 上游客户端 0-RTT 仍为 native；
  完整互操作/降级验证见 [15-Roadmap](../../zlquic/docs/wiki/15-Roadmap.md)）。连接迁移通过
  `PATH_CHALLENGE/PATH_RESPONSE` 做路径校验；PMTU 探测受 `enable_pmtud` 控制；native send pacing
  默认开启（`enable_pacing=true`、`pacing_burst_packets=1`），IPv6 连接/地址已支持；未验证连接
  受 `max_unvalidated_connections` 限制，弱签名证书默认拒绝
  （[14-Protocol-Compliance](../../zlquic/docs/wiki/14-Protocol-Compliance.md)、
  [08-Config-Errors-Logging](../../zlquic/docs/wiki/08-Config-Errors-Logging.md)）。
- `zlquic/src/lib.zig` 末尾仍保留一段“已删除死模块”的旧注释（把 `native_engine.zig` 写成不存在）；
  该注释已滞后于 `engine/native/` 目录，阅读时以目录与 `build.zig` 为准。

### 6.1 zlwebserver 2026-12 新增的数据路径能力

| 能力 | 接线条件 / 边界 | 代码位置 |
|---|---|---|
| HTTP/1.1 pipelining 合批 | 仅明文 H1、非 HTTP/2、非 TLS、无代理/Upgrade/body；只合并完整的简单 GET/HEAD 响应 | `src/core/worker_ops_send.zig` `appendPipelinedResponses` |
| 静态文件零拷贝 | `sendfile(2)`；仅 posix 明文 H1，大文件响应附带源 fd | `src/handler/static.zig`、`src/core/worker_ops_send.zig` |
| 运行时 H2 并发流 | `[tuning].h2_max_streams`，默认 `0` 表示沿用编译期容量；上限受 `build_options.h2_max_streams`（≤128）约束 | `src/main_boot.zig`、`src/pipeline/context.zig` |
| 事件驱动 UDP | peer ring / SHM sub-ring / epoll 事件触发 `drainUdpEvent`，按 `udp_budget` 排空并做 DCID 亲和路由 | `src/core/worker_ops_udp.zig`、`worker_ops_udp_route.zig` |
| 运行时目录 | `[metrics].proc_dir` 优先，其次 `ZLWEBSERVER_RUN_DIR`，否则按后端取默认目录 | `src/main_lifecycle.zig` `resolveRunDir` |
| 多实例上下文 | `server_ctx` 承载每实例的配置与资源边界 | `src/core/server_context.zig` |
| TLS 发送滞留与冲刷 | 2026-12-27：`encryptAndSend` 返回 `SendOutcome{consumed,pending}`；每连接 `tx_pending` 至多滞留当前未写完的一条 TLS record 剩余密文（下次 `encryptAndSend` 先冲刷）；`WouldBlock` 不再直接导致 H2 连接关闭或 `drain_incomplete`；`send_ready` 先冲刷 pending，已接入 pipeline_tls、worker_ops_send、100 Continue、流式文件与 H2 代理路径 | `zlwebserver/src/protocol/tls/tls_engine_io.zig`（TlsEngine）+ `pipeline_tls.zig` / `worker_ops_send.zig` 等 |
| TLS 默认后量子 / SNI / mTLS | 默认启用混合套件 `mlkem768_x25519`（2026-12-20 起）；zlcore 提供 `tls_sni`/`tls_client_auth` 原语，zlwebserver TLS 引擎按 SNI 选证书并调用 `verifyClientAuthAndFinished` 完成 TCP/TLS mTLS，QUIC provider 同样支持 mTLS；zlcore 独立 `sw_engine` 服务端未接入 mTLS/SNI 选择（见 zlcore `10-tls-crypto.md`） | `zlwebserver/src/core/config_types.zig` + `src/protocol/tls/tls_engine*.zig`（+ `zlcore/src/impl/tls/{tls_record,tls_sni,tls_client_auth}.zig`） |
| HTTP/2 流索引 | 2027-01-01：HTTP/2 流表改为开放寻址索引，降低流查找/创建热路径开销 | `zlwebserver/src/protocol/http2/*` |
| HTTP/2/H3 代理与缓存 | 代理鉴权/ACL、代理缓存与缓存旁路、响应级重试、节点慢启动、粘性会话、HTTP 主动健康检查、IPv6 上游、多段 Range、防火墙对端身份；H3 会话桥接拆分 | `zlwebserver/src/core/worker_ops_upstream*.zig`、`proxy/*` |
| 活跃连接自旋/时钟缓存 | 活跃 TCP 连接自旋轮次配置化；事件循环时钟刷新与 TLS/HTTP2 热路径缓存（2026-12-31） | `zlwebserver/src/core/worker_loop.zig` 等 |

## 7. H3 与 TCP 路径的 per-IP 差异（易踩坑）

[protocol/http3/adapter.zig](../../zlwebserver/src/protocol/http3/adapter.zig)：

- 对端地址**经 zlquic 引擎连接级透传**：`Request.peer_ip4` / `peer_known`（L94 注释），
  firewall / guard / rate_limit 因此 **在 H3 上可以按真实来源 IP 决策**；
  并有 2026-10-27 的接线回归测试（L265）。
- TCP 路径的 `zlcore.impl.socket.peerAddr()` 在 zlstack 后端经 daemon peer passthrough v2
  提供 IPv4 + IPv6（`peer_family=10` + `peer_ip6`，2026-12-21 起；仅旧 daemon 无能力位时
  回退 legacy `peer_known=false`，[09](09-zlcore-dual-backend.md) §6）。

结论：H1/H2/H3 与 posix/zlstack（v2 能力协商后 IPv4+IPv6）均可按真实来源 IP 决策；剩余不对称仅在
未协商 peer passthrough v2 的旧 daemon（`peer_known=false` 按 `unknown_peer` 策略）。登记于
[16](16-known-limitations.md) §2.10/§2.12、[17](17-security-boundaries.md) §8。

其它形状约束（adapter L15–16 注释）：

- Alt-Svc 响应头默认值必须与 `zlquic ResponseTemplate.ALT_SVC_STR` **完全一致**，
  且头形状与 `isDefaultHeaders` 判定一致，否则失去预编码快路径；
- 缓冲区必须是 `threadlocal` / 文件作用域：「zlquic 引擎在 dispatch 返回后才……」（生命周期约束）。

## 8. 优雅退出

`mainWithNet` 的收尾（L515–527）被注释点名为一次修复：
「原实现**从不 deinit**，导致关停泄漏 + 统计丢失」，现在逐个 `w.deinit()`，
并在 `DecoupledSocketAdapter` 路径上额外 `globalDeinit(allocator)`。
信号面：`SIGINT` / `SIGTERM` / `SIGHUP`（L535–542，`SIGHUP` 用于配置热加载，P2-3）。

## 相关页面

- [zlwebserver 项目 Wiki](../../zlwebserver/docs/wiki/Home.md) 与 [zlquic 项目 Wiki](../../zlquic/docs/wiki/00-Home.md)（单项目内部细节）
- [16-生态级已知限制与负面清单](16-known-limitations.md)（HTTP/1·2·3 与 TLS 覆盖度）
- [11-接入工具链：SDK 与 CLI](11-sdk-and-cli-toolchain.md)（非 Zig 语言的接入路径）
- [16-生态级已知限制](16-known-limitations.md) §3（`peerAddr`、`-Dengine=native`）

## 编写依据

- 驱动选择与选项：`zlwebserver/src/main.zig` L180–219、L336–372、L515–575；`zlwebserver/build.zig` L7–30。
- 目录结构：`ls zlwebserver/src/{protocol,pipeline,filter}` 实测。
- provider 归属与依赖方向：`zlquic/src/lib.zig` L1–40、`zlquic/src/transport_provider.zig` L1–21。
- ngtcp2 与引擎选项：`zlquic/build.zig` L7/L25–36/L70–76；`zlquic/build.zig.zon` 无 Zig 依赖。
- H3 per-IP：`zlwebserver/src/protocol/http3/adapter.zig` L15–16、L39、L94、L121、L265。
