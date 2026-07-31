# 13:55 脱敏只读复核

证据时间：`2026-07-31 13:55:37 +08:00`。通过 `gameops` 经 SSH 执行只读命令；
未读取 secret 内容、容器环境变量、数据库业务数据、云安全组或备份内容。

## 主机与访问控制

| 项目 | 观察值 |
| --- | --- |
| 主机名 | `ldclouda31629` |
| 系统 | Ubuntu `24.04.4 LTS`，内核 `6.17.0-1021-azure` |
| SSH | `28451/tcp`；root 登录禁用；仅公钥认证；密码认证禁用 |
| UFW | active；默认 `deny (incoming)`、`allow (outgoing)`、`deny (routed)` |
| UFW 固定入站 allow | `28451/tcp`、`80/tcp`、`443/tcp`、`4000/udp`，均含 IPv4/IPv6 |
| systemd failed unit | 无输出 |

UFW 还存在由 Fail2Ban 维护的来源拒绝规则；该规则会随时间变化，不作为固定端口
策略记录。主机另有 `127.0.0.1:8787/tcp` 的 Node 进程监听，不属于 `myserver`
Compose 项目；其配置归属未在本次复核中读取。

## Docker 与活动 release

| 项目 | 观察值 |
| --- | --- |
| Docker Engine / Compose | `29.6.2` / `v5.3.1` |
| data-root / 日志驱动 | `/data/myserver/docker` / `local` |
| 活动 release | `v0.1.0-a17391c3da59` |
| 来源 revision | `a17391c3da5949eef3c9e81577ea804a1c549c33` |
| Compose 校验 | 活动 release 的 `docker compose config --quiet` 成功 |
| 运行容器 | 13 个，均已运行；`auth-http`、`admin-api`、PostgreSQL、Redis、NATS 为 Docker healthy |

运行容器为 Caddy、`admin-api`、`auth-http`、`game-proxy`、`match-service`、
`mail-service`、`game-server`、`metrics-collector`、`announce-service`、
`chat-server`、PostgreSQL、Redis 和 NATS。该清单不证明业务 readiness、服务发现
或端到端连通性。

## 网络与数据服务

| 网络 | 属性 | 容器成员 |
| --- | --- | --- |
| `myserver_edge` | bridge，`172.18.0.0/16` | Caddy、`game-proxy` |
| `myserver_internal` | internal bridge，`172.30.0.0/24` | 全部 13 个运行容器 |

- Caddy 发布主机 `80/tcp`、`443/tcp`；`game-proxy` 发布主机 `4000/udp`。
- PostgreSQL、Redis、NATS 没有主机端口发布；主机监听列表未出现 `5432`、`6379`、
  `4222` 或 `8222`。
- PostgreSQL 为 `16.6`，`max_connections=50`、`shared_buffers=512MB`、
  `wal_level=replica`、`archive_mode=off`。已观察到控制库、五个业务库和
  `postgres` 数据库。
- NATS 的内部 `4222` 与 `8222` 端口可用；运行时 `/varz` 未给出 JetStream 配置键，
  `/jsz` 显示 `0` 个 stream，符合当前 Core NATS 使用边界。
- Redis 管理查询要求认证；本次不读取认证值，因而没有把 AOF、RDB 或淘汰策略标为
  已验证运行事实。

`game-proxy`、`game-server` 和 `match-service` 都挂载共享 socket 卷，但在各自
`/run/myserver` 中均未观察到 Unix socket 节点；local socket 调用保持未验证。

## Caddy、磁盘与备份边界

| 项目 | 观察值 |
| --- | --- |
| Caddy | `v2.10.2`，无 Docker healthcheck，restart policy 为 `unless-stopped` |
| Caddyfile 校验 | valid；命令提示文件未格式化 |
| `/data` | `59G` 总容量，`366M` 已用，`56G` 可用 |
| 受保护配置 | `/data/myserver/secrets` 为 `0700`，13 个 env 文件均为 `0600`、归 `gameops` |
| 备份目录 | `/data/myserver/backups` 未观察到文件 |

本次没有发现可作为 MyServer 备份 artifact、checksum、Restic snapshot 或隔离恢复
演练的证据。不能据此排除异机或外部托管备份。
