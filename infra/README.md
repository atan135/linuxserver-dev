# infra

本目录是单机阶段基础设施部署模板，用于在服务器 `/data/app/infra/` 下运行 Docker Compose。

第一阶段默认启动：

- Caddy
- MariaDB
- Redis
- NATS

观测组件已经预留配置和 Compose profile，后续通过 `--profile observability` 启动：

- node_exporter
- Prometheus
- Loki
- Grafana Alloy
- Grafana
- NATS exporter

## 使用方式

在服务器上准备目录和 secret：

```bash
sudo mkdir -p /data/{app,caddy,mariadb,redis,nats,prometheus,grafana,loki,alloy,logs,backups,releases,secrets}
sudo chown -R gameops:gameops /data/app /data/logs /data/backups /data/releases /data/secrets
sudo chmod 700 /data/secrets

openssl rand -base64 32 > /data/secrets/mariadb_root_password
openssl rand -base64 32 > /data/secrets/mariadb_app_password
openssl rand -base64 32 > /data/secrets/grafana_admin_password
chmod 600 /data/secrets/*
```

部署前复制并检查环境变量：

```bash
cd /data/app/infra
cp .env.example .env
docker compose --env-file .env config
```

启动第一阶段基础组件：

```bash
docker compose --env-file .env up -d caddy mariadb redis nats
docker compose ps
```

后续启动观测组件：

```bash
docker compose --env-file .env --profile observability up -d
```

正式生产前，应把 `.env` 中的镜像 tag 固定到明确版本或 digest，不使用浮动 tag。
