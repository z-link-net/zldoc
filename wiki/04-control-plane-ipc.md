# 04 控制面：UDS 与管理协议

> **文档状态：CURRENT（2026-12-30 源码核查）**
> 控制面是**唯一**跨进程的命令/生命周期通道，全部走 Unix Domain Socket；
> 数据面走共享内存（见 [05](05-shared-memory-dataplane.md)）。本页给出路径、报文格式、
> 消息类型、批量上限、daemon 侧实现落位与管理面命令契约。

## 1. 三条 UDS 通道与默认路径

| 通道 | 默认路径 | 服务端 | 客户端 | 覆盖方式 |
|------|----------|--------|--------|----------|
| **App IPC**（注册/绑定/accept/close/交付） | `/var/run/zlstack.sock` | [zlstack/src/config.zig](../../zlstack/src/config.zig) L13 `DEFAULT_IPC_PATH`、L206 `ipc_path` | [zlcore/src/backends/zlstack/ipc_client.zig](../../zlcore/src/backends/zlstack/ipc_client.zig) L22–30 | 环境变量 `ZLSTACK_IPC_PATH`（两侧都读，默认值必须保持一致） |
| **管理面**（观测/诊断/动态调级） | `/var/run/zlstack-mgmt.sock`（契约清单 `paths.mgmt`） | [zlstack/src/config.zig](../../zlstack/src/config.zig) L12 `DEFAULT_MGMT_PATH` | [zlstack-cli/src/main.zig](../../zlstack-cli/src/main.zig) L21 `DEFAULT_SOCK_PATH` | 配置 `[ipc].mgmt_path` / CLI `--sock` |
| **导出目录**（伪 proc 文件） | `/var/run/zlstack/`（契约清单 `paths.proc`） | [zlstack/src/config.zig](../../zlstack/src/config.zig) L14 `DEFAULT_PROC_PATH` | CLI `doctor`、外部采集 | 配置 `proc_path`；为空则跳过导出（`mgmt_server.zig` L928、L1133） |

补充事实：

- 非 root 的 systemd 部署会把路径移出 `/var/run`，代码注释已声明该约定
  （[zlstack/src/main.zig](../../zlstack/src/main.zig) L21）；改路径时**必须同步** zlcore/CLI 默认值。
- 分片配置模块与总配置模块各写了一份相同的默认值
  （[zlstack/src/config/ipc_config.zig](../../zlstack/src/config/ipc_config.zig) L4–5），
  属于重复定义，维护时需同时改（登记于 [16](16-known-limitations.md) §4）。

## 2. App IPC 报文格式

[ipc.zig](../../zlstack-abi/src/ipc.zig) 与清单生成的
[zstack_abi_contract.h](../../zlstack-abi/include/zstack_abi_contract.h)：

```text
IpcHeader (extern, 8 字节)
  magic     : u32 = 0x5A4C5354 ("ZLST")   ← 跨仓硬编码校验，不可单方改值
  msg_type  : IpcMsgType (u8)
  reserved  : u8 = 0                        ← 非 0 即被判为非法头
  len       : u16                           ← 后续载荷长度
MAX_IPC_RECORD_BYTES = 4096                 ← 含头部在内的单条控制记录上限（AcceptBatch v2 2504B）
```

### 2.1 消息类型全表（1..18，19 空缺）

| 值 | 名称 | 用途 |
|----|------|------|
| 1 | `register_app` | App 注册，返回协商能力、SHM 池信息与 fd；协商 `NEG_CAP_WORKER_RX_EFD` 时响应 SCM_RIGHTS 为 `[rx_efd, tx_efd, worker0..N-1]`（共 `2+worker_count` 个），否则为 `[rx_efd, tx_efd]`（legacy 0 个） |
| 2 | `bind_port` | 绑定单个监听端口 |
| 3 | `connect_req` | 主动外连 |
| 4 | `accept_conn` | 接受单个连接（v2 追加 `peer_ip4/peer_ip6/peer_port/peer_family/generation`；旧 client 收 legacy 16B 前缀） |
| 5 | `close_conn` | 关闭单个连接 |
| 6 | `async_event` | 异步事件通道上的事件推送 |
| 7 | `register_async` | App 二次 connect，专用于纯 `async_event` 通道 |
| 8 | `bind_port_all` | 把监听端口广播绑定到所有 processing shards |
| 9 | `register_worker` | 注册 worker 并分配 AF_XDP 队列 |
| 10 | `bind_udp_port` | 绑定 UDP 端口 |
| 11 | `handoff_takeover` | 零停机连接迁移 / 热接管 |
| 12 | `accept_conn_batch` | 批量 accept（v2 追加 64 槽 IPv4/IPv6/端口/generation 数组，总 2504B；legacy 584B 兼容） |
| 13 | `close_conn_batch` | 批量 close（根除 FIN 洪峰下的 UDS 拥塞） |
| 14 | `share_umem` | daemon 把 UMEM memfd 共享给 app（直接 UMEM 借出零拷贝 TX） |
| 15 | `set_tls_crypto` | 下发对称密钥以启用网卡 Inline TLS 卸载（**daemon 未接线，显式返回 NOT_SUPPORTED**，见 [16](16-known-limitations.md) §2） |
| 16 | `get_dns_config` | 返回 daemon `[dns]` 上游给 zldns；需协商 `NEG_CAP_DNS_CONFIG` |
| 17 | `bind_udp_auto` | daemon 选择独占临时 UDP 端口并返回 listener |
| 18 | `shard_direct_attach` | 分配 Shard-Direct 独立 region（`ZLSD` v1），成功时经 SCM_RIGHTS 回 1 个 memfd；需 `requested_abi_version >= 5` 且回置 `NEG_CAP_SHARD_DIRECT` |

> 历史兼容：原 `prepare_udp_ownership=18` / `activate_udp_ownership=19` 已退役删除
> （见 [16](16-known-limitations.md) §2.11）；能力位 bit34 现为 `NEG_CAP_WORKER_RX_EFD`、
> bit35 现为 `NEG_CAP_SHARD_DIRECT`。当前 zlstack 注册**强制要求** `requested_abi_version >= 5`，
> 低于 5 返回 `NOT_SUPPORTED`（旧数据面已移除）。

### 2.2 批量上限

| 常量 | 值 | 载荷后果 |
|------|-----|----------|
| `ACCEPT_BATCH_MAX` | 64 | 批量 accept 响应 v2 含 `conn_ids[64] + queue_ids[64] + peer_ip4/port/generation/peer_ip6`，总 2504B（legacy 584B）；`MAX_IPC_RECORD_BYTES` 因此扩到 4096 |
| `CLOSE_BATCH_MAX` | 32 | 批量 close 载荷 `conn_ids: [32]u64` = 256B（总记录 264B+头） |

两者都进入 `c_layout_oracle` 的校验面（[c_layout_oracle.zig](../../zlstack-abi/src/c_layout_oracle.zig) L71）。

## 3. daemon 侧实现落位

App IPC 服务端全部在 [zlstack/src/ipc/uds/](../../zlstack/src/ipc/uds)（34 个文件）。按职责分组：

| 分组 | 文件 |
|------|------|
| 服务与事件循环 | `server.zig`、`handler.zig`、`io.zig`、`epoll_register.zig`、`eventfd_pool.zig`、`limits.zig`、`cfg_injection.zig`、`state.zig`、`state_conn.zig`、`state_observability.zig`、`state_schedule.zig`、`util.zig` |
| 注册与绑定 | `register.zig`、`bind.zig`、`conn_install.zig`、`connect.zig`、`app.zig`、`app_registry.zig`、`worker_tables.zig` |
| Accept / Close | `accept.zig`、`close_conn.zig`、`handoff.zig`、`cleanup.zig` |
| 数据面投递与回收 | `shm_forward.zig`、`delivery_route.zig`、`delivery_ack.zig`、`delivery_flush.zig`、`tx_dispatch.zig`、`tx_schedule.zig`、`retry_wake.zig`、`reaped_traffic.zig`、`traffic_retry.zig`、`completion_scan.zig` |
| Shard-Direct | `shard_direct_attach.zig`（region 分配/初始化/销毁；TX 已由 Shard-Direct lane 统一承载，旧 `tx_drain*.zig` 已移除） |

线程模型（代码事实）：daemon 侧 UDS worker 各自一个 epoll，处理注册/绑定/accept/close/handoff/交付冲刷与调度；
IO worker 与 processing worker 属于数据面调度，见 [07](07-backend-drivers.md) 与 [06](06-end-to-end-flows.md)。

## 4. 管理面协议（zlstackd ↔ zlstack-cli）

[mgmt_proto.zig](../../zlstack-abi/src/mgmt_proto.zig)：

```text
MgmtHeader (extern, 16 字节定长)
  magic     : u32 = 0x5A4C4D47 ("ZLMG")
  version   : u16 = 1 (MGMT_VERSION)
  msg_type  : MsgType (u16)
  body_len  : u32
  status    : u16      // 0 = OK，非 0 = 错误码
```

`MsgType` 分类（同一模块内）：

| 类别 | 请求 / 响应 |
|------|-------------|
| 文本命令（向前兼容） | `raw_text_cmd` 0x0001 / `raw_text_resp` 0x0002 |
| 套接字快照 | `req_sockets` 0x0101 → `resp_sockets_hdr` 0x0102 / `resp_sockets_chunk` 0x0103 / `resp_sockets_end` 0x0104 |
| Worker 看板 | `req_workers_top` 0x0201 / `resp_workers_top` 0x0202 |
| 连接跟踪 | `req_conntrack` 0x0301 / `resp_conntrack` 0x0302 |
| 抓包镜像控制 | `req_mirror_control` 0x0401 / `resp_mirror_ack` 0x0402 |
| 崩溃黑匣子 | `req_trigger_dump` 0x0501 / `resp_trigger_dump_ack` 0x0502 |

> **F9 契约边界**：该模块是 Zig↔Zig 私有协议，**不在** `include/zstack_abi.h` 中声明，
> 因此不纳入 C↔Zig layout oracle；改字段必须两侧同版本重编（模块头注释）。

## 5. daemon 命令白名单与 CLI 子命令映射

CLI 侧维护两份表，构成「单一来源」：

- `DAEMON_COMMANDS`：**38 条**白名单，形如 `show <sub>` / `show <sub>-json` / `mirror on|off|status` / `log set-level`
  （[zlstack-cli/src/main.zig](../../zlstack-cli/src/main.zig) L228–267）；
  匹配规则为「全等或以 `known + 空格` 为前缀」，因此允许带参数（`daemonCommandExists` L269–276）。
- `COMMANDS`：CLI 子命令 → daemon 原始命令的映射（`--raw` 语义、别名、分组），
  见 [11-接入工具链](11-sdk-and-cli-toolchain.md) §3。

**真实协议带 `show` 前缀**：早期文档里省略 `show` 的示例已失效
（[zlstack/docs/wiki/14-testing-and-limitations.md](../../zlstack/docs/wiki/14-testing-and-limitations.md) §6 漂移登记）。

跨仓一致性由脚本裁决，而非人工约定：

```bash
cd zlstack && python3 scripts/gate/check_cli_daemon_key_contract.py     # 键名/命令契约
```

## 6. 观测导出：`proc_path` 下的伪文件

daemon 把管理面同一份渲染结果写入 `{proc_path}/<name>`（`writeProcFile`，
[mgmt_server.zig](../../zlstack/src/observability/mgmt_server.zig) L1132–1145）。实测写入的文件名共 **17 个**：

```text
app-runtime  batch  capacity  contract  drop  flow  io-plane  listeners  pipeline
queue  stage  stats  stats.bin  tx  wakeup  workers  zlink
```

`contract` 是 2026-12-06 新增的契约决策视图：解析后的 `app_ipc_path`/`mgmt_path`/`proc_path`、
各版本轴、`layout_hash`、`state=idle|active`、`app_count` 与批量上限。per-app negotiated caps
仍看 `app-runtime`；SDK 侧 partial write 计数不在 daemon。

- 除 `stats.bin` 为**二进制**（`StatsFileHeader(16B) + StatsSnapshot(88B)`，头魔数同为 `"ZLST"`、`version = 1`）外，其余为文本。
- 裸 `StatsSnapshot` 兼容已删除：CLI/daemon 只接受带 `StatsFileHeader` 的版本化文件；无魔数即 `unknown`/拒绝。
- `/dev/shm/zlstack_stats` 是 CLI 侧的共享内存统计入口
  （[zlstack-cli/src/main.zig](../../zlstack-cli/src/main.zig) L1489）；CLI 不跨仓 import daemon 结构，
  而是在 [shm_stats.zig](../../zlstack-cli/src/shm_stats.zig) 保留一份**带编译期布局断言的镜像定义**
  （`FileHeader` 必须 16B、`SnapshotPrefix` 必须 5×u64），并由 §5 的脚本做跨仓对账。
- 格式无法识别时 CLI 必须输出 SKIP 而不是全 0（`Format.unknown` 语义，shm_stats.zig L46–52），
  这是「伪健康」误判的关键防线。

## 7. 失败语义与排障入口

| 现象 | 判读 | 依据 |
|------|------|------|
| 后端初始化失败 | **fail-closed 直接退出**，不自动回退到 TAP | [backend/trait.zig](../../zlstack/src/backend/trait.zig) 「CONTRACT 架构：后端要么初始化成功，要么失败退出」 |
| CLI 连不上管理面 | 退出码 `2`（`EXIT_DAEMON_UNREACHABLE`），errno 归因见 `describeErrno` | [main.zig](../../zlstack-cli/src/main.zig) L416–422、[client.zig](../../zlstack-cli/src/client.zig) |
| CLI 数据源不可用 | 退出码 `3`（`EXIT_DEGRADED`） | 同上 L429 |
| CLI 选项非法 | 退出码 `4`（`EXIT_USAGE`） | 同上 L418 |
| App 收到 `-6 BACKEND_UNAVAILABLE` | daemon 未就绪或 `ZLSTACK_IPC_PATH` 不一致 | [error.zig](../../zlstack-abi/src/error.zig)、[zlstack-sdk Wiki 09](../../zlstack-sdk/docs/wiki/09-troubleshooting.md) §1.1 |

## 相关页面

- 数据面环与描述符：[05-数据面：共享内存环与零拷贝](05-shared-memory-dataplane.md)
- 注册/收发/关闭时序：[06-端到端调用时序](06-end-to-end-flows.md)
- CLI 契约与 SDK：[11-接入工具链：SDK 与 CLI](11-sdk-and-cli-toolchain.md)

## 编写依据

- 路径默认值：`zlstack/src/config.zig` L12–14 与 L202–208、`zlstack/src/config/ipc_config.zig` L4–12、
  `zlcore/src/backends/zlstack/ipc_client.zig` L22–30、`zlstack-cli/src/main.zig` L21。
- 消息与常量：`zlstack-abi/src/ipc.zig` 逐行；批量上限 L189/L218。
- 管理协议：`zlstack-abi/src/mgmt_proto.zig` L19–60。
- 白名单与导出文件：`zlstack-cli/src/main.zig` L228–276；`zlstack/src/observability/mgmt_server.zig` 的
  `writeProcFile` 调用点枚举（`grep -rn 'writeProcFile(rt, "' zlstack/src/observability`）。
