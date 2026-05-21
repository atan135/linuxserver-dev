# Docker Compose

更新时间：2026-05-21

Docker Compose 是本项目单机阶段的服务编排工具。它负责把 Caddy、MariaDB、Redis、NATS、监控日志组件和业务容器组织成可重复启动、停止、升级和回滚的部署单元。

## 用途

- 用一个 `compose.yaml` 描述多个服务。
- 管理容器网络、卷、环境变量、端口、依赖和重启策略。
- 支持基础设施和业务服务按文件拆分，例如 `compose.infra.yaml`、`compose.app.yaml`。
- 方便在开发服、灰度服和首个小规模单区节点复用部署方案。

## 推荐目录

```text
/data/app/infra/
  compose.yaml
  .env.example
  caddy/
  mariadb/
  redis/
  nats/
  prometheus/
  loki/
  alloy/
```

正式 `.env` 不提交 Git。仓库只保留 `.env.example`，写变量名和用途，不写真实密码。

## 基础模板

```yaml
name: myserver-infra

networks:
  internal:
    driver: bridge

services:
  example:
    image: example/image:fixed-version
    restart: unless-stopped
    networks:
      - internal
    ulimits:
      nofile:
        soft: 524288
        hard: 524288
```

生产服务不要直接使用 `latest`。先在测试环境验证镜像版本，再写入固定 tag。

## 常用命令

```bash
cd /data/app/infra

docker compose config
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=200 -f
docker compose restart <service>
docker compose down
```

仅更新一个服务：

```bash
docker compose pull <service>
docker compose up -d <service>
docker compose ps <service>
```

查看最终展开后的配置：

```bash
docker compose --env-file .env config
```

## 端口策略

- Caddy 绑定宿主机 `80/tcp`、`443/tcp`。
- `game-proxy` 绑定宿主机 `4000/udp`，如需要再绑定 `14000/tcp`。
- MariaDB、Redis、NATS、Prometheus、Grafana、Loki、node_exporter 不直接绑定公网。
- 管理后台和 Grafana 通过 Caddy、VPN、IP allowlist 或 Zero Trust 暴露。

## 配置要求

关键服务建议统一配置：

```yaml
restart: unless-stopped
logging:
  driver: json-file
  options:
    max-size: "100m"
    max-file: "5"
```

长连接和高并发服务加：

```yaml
ulimits:
  nofile:
    soft: 524288
    hard: 524288
```

数据库、Redis、NATS、Prometheus、Grafana、Loki 必须挂载持久化目录到 `/data`。

## 巡检重点

```bash
docker compose ps
docker compose logs --tail=100 <service>
docker inspect <container> --format '{{json .HostConfig.RestartPolicy}}'
docker inspect <container> --format '{{json .HostConfig.Ulimits}}'
```

## 参考资料

- Docker Compose 文档：https://docs.docker.com/compose/
- Compose 文件参考：https://docs.docker.com/reference/compose-file/
