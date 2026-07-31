# Docker 配置脱敏备份

采集时间：`2026-07-31T02:38:52Z`（`2026-07-31 10:38:52 +08:00`）

这是从生产主机以只读 SSH 命令采集的 Docker 配置和运行态快照。采集时活动 Compose 项目为 `myserver`，活动发布包为 `v0.1.0-a17391c3da59`，共运行 13 个容器。该主机为 Ubuntu 24.04.4 LTS，Docker Engine 为 29.6.2，Docker Compose 为 v5.3.1。

## 快照范围

| 分类 | 内容 |
| --- | --- |
| Docker daemon | [system/daemon.json](system/daemon.json)、[system/docker-systemd-units.txt](system/docker-systemd-units.txt)、[system/docker.service.d/10-data-mount.conf](system/docker.service.d/10-data-mount.conf) |
| 活动发布配置 | [release/compose.production.yml](release/compose.production.yml)、[脱敏环境变量示例](release/compose.production.env.example)、基础组件配置和 [RELEASE](release/RELEASE) |
| 发布脚本 | [scripts/apply-release.sh](scripts/apply-release.sh)、[scripts/initialize-production-secrets.sh](scripts/initialize-production-secrets.sh) |
| Docker 运行态 | [runtime/docker-info.txt](runtime/docker-info.txt)、项目/容器/网络/卷清单及容器挂载、端口、重启策略和资源限制摘要 |
| Secret 清单 | [runtime/release-secrets-manifest.tsv](runtime/release-secrets-manifest.tsv)，仅含文件名和大小 |

快照显示 Docker data-root 为 `/data/myserver/docker`，日志驱动为 `local`。活动项目使用一个公网 `edge` bridge 网络和一个 `internal` bridge 网络；主机绑定端口为 Caddy 的 `80/tcp`、`443/tcp`，以及 `game-proxy` 的 `4000/udp`。Caddy 的 `443/udp` 仅为容器暴露端口，未绑定主机端口。其余业务和数据服务保持在 internal 网络中。

## 脱敏规则

- `/data/myserver/secrets/*.env` 的内容未被导出；只保留清单。
- `compose.production.env` 不纳入快照；[compose.production.env.example](release/compose.production.env.example) 的所有赋值均替换为 `<REDACTED>`。
- 配置和脚本中名称含 `password`、`secret`、`token`、`key`、`credential`、`auth`、`cookie`、`dsn` 等的赋值均替换为 `<REDACTED>`。
- 含凭据的 HTTP URL、认证头和数据库/Redis/NATS 连接 URL 均替换为占位符。
- 容器运行态不包含 `docker inspect` 的环境变量、完整标签或任何 secret 文件内容。

## 未包含内容

此目录是配置备份与运行态证据，不是可直接恢复的完整灾备包。它不包含 Docker 卷数据、PostgreSQL 数据、Redis/NATS 数据、Caddy 证书与账户数据、镜像层、私钥或生产 secret。恢复部署时必须从受控 secret 存储重新提供 `/data/myserver/secrets/*.env`，并另行恢复有状态数据卷。

配置文件中的脱敏占位符不可用于启动生产环境。需要重新采集时，应创建新的时间戳目录，保留本目录作为本次运行状态的历史证据。
