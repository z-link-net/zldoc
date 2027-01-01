# zldns：DNS 应用（DoH / DoT / DoQ）

> 状态：CURRENT（2026-12-21 源码核查；含 DoQ 流/队列内存预算与模块重命名）。本文只写 zldns 的能力边界与入口；跨仓契约以
> [`docs/cross-project-alignment.md`](../../docs/cross-project-alignment.md) 为准。

## 1. 定位

`zldns` 是纯 Zig 实现的 DNS 查询/服务应用，不内嵌或调用 Python。两种后端共用 zlcore 的 DNS 状态机：

| 后端 | 传输 | 说明 |
|---|---|---|
| `posix` | 内核 UDP/TCP socket | 常规解析；UDP 截断后回退 TCP |
| `zlstack` | zlstackd 的 UDS/SHM 用户态栈 | 上游由 daemon `[dns].servers` 配置，当前 IPv4、A/AAAA |
| `both` | 两路并发 | 单路失败时保留另一路结果，退出码非零 |

记录类型 `a` / `aaaa` / `both`；`both` 并行请求 A 与 AAAA。

2026-12 重构后，`src/` 按职责拆为独立模块（不再集中在少数大文件）：

| 模块 | 职责 |
|---|---|
| `forward.zig` / `server.zig` | 明文递归转发与会话 |
| `encrypted.zig` / `http1.zig` | DoH/DoT 加密上游、HTTP/1.1 封装 |
| `tls_client.zig` / `tls_server.zig` | 纯 Zig TLS 1.3 客户端/服务端 |
| `quic_client.zig` / `quic_server.zig` | DoQ 客户端/服务端（zlquic native 引擎） |
| `cache.zig` / `cert_gen.zig` | 跨进程正缓存、自签/ML-DSA 证书生成 |
| `query_cmd.zig` / `server_cmd.zig` / `cli.zig` | `query`/`serve` 子命令与参数解析 |
| `config.zig` / `net_util.zig` / `signals.zig` / `cancel.zig` | 配置、地址工具、信号与取消 |

模块拆分不改变命令行、配置键与退出码语义；入口仍是 `src/main.zig`。

## 2. 三种使用形态

### 2.1 明文查询（`query`）

```sh
zldns query example.com --config zldns.toml
zldns query example.com --config zldns.toml --backend both --type both
zldns query example.com --config zldns.toml --backend posix --type AAAA
```

### 2.2 加密上游客户端

`[encrypted]` 支持三种传输，均走本机内核 socket，由 Zig 原生实现：

| `backend` | 协议 | 默认端口 | 封装 |
|---|---|---|---|
| `https` | DoH（RFC 8484） | 443 | HTTP/1.1 POST `application/dns-message` |
| `tls` | DoT（RFC 7858） | 853 | TLS 1.3 + DNS 长度前缀 |
| `quic` | DoQ（RFC 9250） | 853 | zlquic 原生 QUIC，独立双向流 |

- 优先 **X25519MLKEM768** 混合 KEX，服务端不支持时回退 X25519。
- 证书默认校验系统 CA；`ca_file` 可指定信任 CA。
- 可用 `min_rsa_bits`（默认 2048）、`allow_rsa/allow_ecdsa/allow_ed25519` 收紧签名策略；128 位目标建议 3072 或 ECDSA P-256/Ed25519。

### 2.3 加密 DNS 服务端（`serve`）

```sh
zldns serve --config zldns.toml
```

| 配置 | 行为 |
|---|---|
| `addresses` | IPv4/IPv6 字面量，默认 `["127.0.0.1"]` |
| `https_port` / `https_path` | DoH（HTTP/1.1，GET/POST），默认路径 `/dns-query` |
| `tls_port` | DoT；单连接可连续查询 |
| `quic_port` | DoQ；可与 DoT 同端口（TCP/UDP 分离） |
| `cert_file` / `key_file` / `ocsp_file` | PEM 证书/私钥；`ocsp_file` 为 BasicResponse DER，随叶证书 staple |
| `upstream_address` / `upstream_port` | 递归上游，默认 53；UDP 截断后回退 TCP |
| `timeout_ms` / `max_inflight` | 单次转发/读写超时；活跃连接与流共享容量 |

就绪时输出 `ZLDNS_SERVER_READY`；SIGINT/SIGTERM 优雅收尾。服务端转发时随机化上游事务 ID 并校验响应问题段；DoQ 要求客户端在独立双向流发送长度前缀报文且事务 ID 为 0。

## 3. 缓存

设置 `[cache].directory` 启用跨进程正缓存（目录需私有、如 `0700`）。缓存键包含上游、传输、校验配置、名称与记录类型；`capacity` 默认 256；TTL 取 CNAME 链与最终记录最短值，受 `max_ttl` 与 DoH HTTP 缓存指令约束。TTL=0、失败与负响应不缓存。

## 4. 安全边界与 ML-DSA（实验性）

- 生产建议：**X25519MLKEM768 混合 KEX + P-256 签名**。
- `allow_mldsa` 默认关闭。开启后仅与自家纯 Zig 客户端互通（草案 `draft-ietf-tls-mldsa-06`，`mldsa65(0x0905)`）。
- 生成自签 ML-DSA-65 证书/链：`gen-pqc-cert` / `gen-pqc-chain` / `gen-pqc-hierarchy`（可同时产出 `ocsp.der`、`crl.der`）。
- 客户端吊销/装订：`require_ocsp = true` 强制 OCSP staple；`crl_file` 启用 CRL 校验；OCSP 支持 issuer 直签与 delegated responder。
- **仍不支持**：真实/公共 CA 根、CT 日志、在线 OCSP HTTP 传输。

## 5. 退出码

| 码 | 含义 |
|---|---|
| 0 | 返回地址或显示帮助 |
| 2 | 参数无效 |
| 3 | NXDOMAIN、NODATA 或字面量地址族不匹配 |
| 4 | 超时 |
| 5 | 配置、传输、协议或关闭失败 |
| 130 | 取消 |

## 6. 测试与验证

```bash
cd zldns && zig build test          # 单测 + 单仓风格门禁
cd zldns && zig build e2e           # 回环 DoH/DoT/DoQ（需 openssl；DoQ 需 aioquic）
python3 zldns/tests/encrypted_e2e.py zldns/zig-out/bin/zldns
python3 zldns/tests/server_e2e.py    zldns/zig-out/bin/zldns
zldns/tests/run_zlstack_e2e.sh ...   # 独立 netns + 真实 zlstackd 双后端
```

跨仓矩阵：`scripts/run_zldns_matrix.py`（或 `CONTRACT_WITH_ZLDNS=1 ./scripts/contract_gate.sh`）。

## 7. 已知限制

- 服务端与加密客户端均走本机内核 socket；用户态同步 UDS 操作受 zlcore 控制面等待限制。
- `zlstack` 后端的 DNS 上游由 daemon 配置，当前仅 IPv4 传输、A/AAAA。
- ML-DSA 仅实验互通；无公共 CA/CT/在线 OCSP。
- 负响应与失败不缓存。

## 8. 仓库内文档

- [zldns 架构](../../zldns/docs/wiki/01-architecture.md)
- [zldns 配置与测试](../../zldns/docs/wiki/02-config-and-testing.md)
- [zldns 已知限制](../../zldns/docs/wiki/03-known-limitations.md)

## 2026-12 近期变更（源码核查）

- 模块拆分/重命名：`netutil.zig` → `net_util.zig`、`certgen.zig` → `cert_gen.zig`，新增 `quic_udp.zig` 承载 DoQ UDP 路径（`8cd88fb`）。
- DoQ 服务端新增硬内存预算：单连接流缓冲 `4 * 65535` B、待处理作业队列 1024 项 / 8 MiB、待发送完成队列 1024 项 / 8 MiB、QUIC `max_streams_bidi=256`/`uni=8`；超限关闭连接/流（`6276604`）。
- TOML 依赖改为远程 `zig-toml`（`f220179`），不再本地 vendor；post-handshake crypto 解析错误在 `a0ad6e5` 中忽略。
- 详细架构/配置/限制见 [zldns/docs/wiki/01-architecture.md](../../zldns/docs/wiki/01-architecture.md)、[02-config-and-testing.md](../../zldns/docs/wiki/02-config-and-testing.md)、[03-known-limitations.md](../../zldns/docs/wiki/03-known-limitations.md)。
