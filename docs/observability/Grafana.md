# Grafana

更新时间：2026-05-21

Grafana 是本项目的观测入口，用于查看 Prometheus 指标和 Loki 日志。

## 用途

- 查看服务器资源、数据库、Redis、NATS、业务服务指标。
- 查询和过滤 Loki 日志。
- 建立游戏网关、在线人数、房间 tick、登录失败率等业务面板。
- 后续接入告警展示。

## 部署方式

推荐 Docker Compose 部署，不直接公网开放 `3000/tcp`。需要访问时通过 Caddy、VPN、IP allowlist 或 Zero Trust。

```yaml
services:
  grafana:
    image: grafana/grafana-oss
    restart: unless-stopped
    environment:
      GF_SERVER_ROOT_URL: https://grafana.example.com/
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD__FILE: /run/secrets/grafana_admin_password
    volumes:
      - /data/grafana:/var/lib/grafana
    secrets:
      - grafana_admin_password
    expose:
      - "3000"
    networks:
      - internal

secrets:
  grafana_admin_password:
    file: /data/secrets/grafana_admin_password
```

生产前应固定镜像 tag，并替换默认管理员密码。

## 数据源

建议初始配置两个数据源：

- Prometheus：`http://prometheus:9090`
- Loki：`http://loki:3100`

可以通过 Grafana UI 添加，也可以后续用 provisioning 文件管理。

## 基础使用

```bash
docker compose ps grafana
docker compose logs --tail=200 grafana
```

通过受控入口访问：

```text
https://grafana.<your-domain>
```

不要直接开放 `3000/tcp` 到公网。

## 初始面板

建议优先建立：

- 主机资源面板。
- Docker 容器面板。
- PostgreSQL 面板。
- Redis 面板。
- NATS 面板。
- 游戏网关连接数和包量面板。
- 登录、匹配、房间、邮件、公告等业务 API 面板。
- Loki 日志查询视图。

## 巡检重点

- 管理员密码是否已修改。
- 是否开启匿名访问；生产环境不建议开启。
- 数据源是否健康。
- `/data/grafana` 是否备份。
- Grafana 入口是否有访问控制。

## 参考资料

- Grafana Docker 安装文档：https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/
