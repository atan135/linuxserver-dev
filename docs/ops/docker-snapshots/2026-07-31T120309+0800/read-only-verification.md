# 脱敏只读复核结果

证据时间：`2026-07-31 12:03:09 +08:00`。所有结论仅表示采集时的状态。

## 资源与 PostgreSQL

| 项目 | 观察值 |
| --- | --- |
| `/data` | `59G` 总容量，`348M` 已用，`56G` 可用，`1%` 已用 |
| PostgreSQL 数据卷占用 | `104M`（`myserver_postgres-data`） |
| PostgreSQL | `16.6` |
| `max_connections` | `50` |
| `shared_buffers` | `512MB` |
| `wal_level` | `replica` |
| `min_wal_size` / `max_wal_size` | `80MB` / `1GB` |
| `archive_mode` | `off` |
| 慢查询日志阈值 | `1s` |

参数通过 PostgreSQL 容器内、连接为 `myserver` 的只读 `SHOW` 查询取得。尝试
以 `postgres` 角色连接时返回“role does not exist”；该结果与 11:16 旧快照的
角色名观察不一致，未在本次复核中解释或改变任何角色。

`/data/myserver/backups` 下的文件数为 `0`。目录存在不能证明备份、Restic 异机
保存或恢复能力；`archive_mode=off` 也不构成 WAL 归档或时间点恢复证据。

## 配置键、发现与 socket

对 `auth-http`、`admin-api`、`game-server`、`game-proxy`、`chat-server`、
`announce-service`、`mail-service` 的运行环境只做键和值状态检查，结果如下：

- `REDIS_URL`、`NATS_URL`、`REGISTRY_URL` 均已设置，且未匹配 `127.0.0.1` 或
  `localhost`。
- `SERVICE_INSTANCE_ID`、`REGISTRY_ENABLED`、`DISCOVERY_REQUIRED` 均已设置。
- 未在上述输出中观察到名为 `SERVICE_ZONE` 的变量；不能推定没有其他等效配置，
  也不能据此证明 zone 配置正确。

`metrics-collector` 的 `REDIS_URL`、`NATS_URL`、`REGISTRY_URL` 已设置；本次未
检查其值、消费状态或业务指标。

在 `game-proxy` 与 `game-server` 容器内，`game-server`、`redis`、`nats` 的
Docker DNS 均可解析。`game-proxy`、`game-server`、`match-service` 的
`/run/myserver` 目录在采集时都没有 Unix socket 节点。共享卷挂载事实仍成立，
但当前不能将 local socket 调用标为通过。

## Secret、观测与网络

| 项目 | 观察值 |
| --- | --- |
| `/data/myserver/secrets` | `0700`，owner/group 均为 `gameops` |
| secret 文件数量 | `13`；未读取文件名以外的内容或值 |
| 观测容器 | 仅观察到运行中的 `metrics-collector` |
| 主机公开监听 | `28451/tcp`、`80/tcp`、`443/tcp`、`4000/udp`（IPv4/IPv6） |
| 数据服务主机监听 | 未观察到 PostgreSQL `5432`、Redis `6379`、NATS `4222/8222` |

本次未读取 container health log 或应用日志，也未检查 Caddy 运行时路由、后台
访问控制、云安全组、Prometheus/Loki/Grafana/Alloy 进程、告警规则或指标消费。
这些事项保持未验证。
