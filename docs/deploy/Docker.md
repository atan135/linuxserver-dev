# Docker Engine

更新时间：2026-07-31

Docker Engine 是当前 MyServer 单机生产部署的容器运行时。Docker Compose 负责
应用和基础组件编排；服务器裸机只负责 Ubuntu、安全、磁盘、Docker daemon 和
防火墙。

## 已验证现网状态

2026-07-31 13:55 的只读复核确认：

| 项目 | 值 |
| --- | --- |
| Docker Engine | `29.6.2` |
| Docker Compose | `v5.3.1` |
| data-root | `/data/myserver/docker` |
| 日志驱动 | `local` |
| 活动项目 | `myserver`，13 个运行容器 |

完整证据见 [只读复核](../ops/docker-snapshots/2026-07-31T135537+0800/live-readonly-verification.md)。
不要用旧的 `/data/docker`、`json-file` 或 MariaDB 模板覆盖 daemon 配置。

## 部署边界

- 当前生产来源是 MyServer 的版本化 release Compose，不是本仓库 `infra/` 的
  历史 MariaDB 模板。
- `game-proxy` 使用 bridge `edge` 网络并发布 `4000/udp`，不是 host 网络。
- PostgreSQL、Redis、NATS 位于 internal 网络，未发布主机端口。
- 发布、回滚、迁移和 secret 引用遵循
  [生产部署契约](生产部署契约.md)。

## 只读巡检

以下命令可由拥有 Docker 权限的运维用户执行，不输出 `.env` 或容器环境变量：

```bash
docker version
docker compose version
docker info --format '{{.DockerRootDir}} {{.LoggingDriver}}'
docker compose ls
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker system df
```

对活动 release 的 Compose 校验使用受保护环境文件路径，并且只记录退出状态：

```bash
docker compose --env-file compose.production.env -f compose.production.yml config --quiet
```

## 变更限制

- 不在运行中的主机上直接修改 daemon `data-root`、日志驱动或 registry 配置。
- 不使用浮动镜像 tag；发布 record 必须固定镜像 digest。
- 清理镜像、容器、卷或网络前，先核对 release 与回滚需要；不得删除数据库卷。
- 容器健康不能替代 migration、readiness、备份或恢复演练证据。

## 参考资料

- Docker Ubuntu 安装文档：https://docs.docker.com/engine/install/ubuntu/
- Docker Compose 文档：https://docs.docker.com/compose/
