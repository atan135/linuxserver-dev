# Prometheus

更新时间：2026-05-21

Prometheus 是本项目的指标采集和时序存储组件。它通过 scrape 拉取 node_exporter、NATS exporter、Caddy、业务服务等组件暴露的 `/metrics`。

## 用途

- 采集主机、容器、数据库、消息、业务服务指标。
- 保存短期时序数据。
- 为 Grafana 提供查询数据源。
- 后续可通过 Alertmanager 接入告警。

## 部署方式

推荐 Docker Compose 部署，不公网开放 `9090/tcp`：

```yaml
services:
  prometheus:
    image: prom/prometheus
    restart: unless-stopped
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=15d
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - /data/prometheus:/prometheus
    expose:
      - "9090"
    networks:
      - internal
```

生产前应固定镜像 tag，并按磁盘容量调整保留时间。

## 配置示例

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: node
    static_configs:
      - targets:
          - node-exporter:9100
```

业务服务后续应提供 `/metrics`，再加入 `scrape_configs`。

NATS 监控端点是 JSON，不应直接当 Prometheus 指标抓取。需要增加 NATS exporter：

```yaml
services:
  nats-exporter:
    image: natsio/prometheus-nats-exporter
    restart: unless-stopped
    command:
      - -varz
      - -connz
      - -jsz=all
      - http://nats:8222
    expose:
      - "7777"
    networks:
      - internal
```

再加入 Prometheus：

```yaml
scrape_configs:
  - job_name: nats
    static_configs:
      - targets:
          - nats-exporter:7777
```

PostgreSQL 和 Redis 需要通过已批准的 exporter 或应用指标纳入 Grafana 面板和
告警。现网尚未从运行快照验证 Prometheus 的实际部署或抓取结果。

## 基础使用

```bash
docker compose ps prometheus
docker compose logs --tail=200 prometheus
curl http://127.0.0.1:9090/-/ready
```

如果 Prometheus 没有绑定宿主机端口，可从容器网络或通过 Caddy 的受控入口访问。

## 巡检重点

- Targets 是否 `UP`。
- scrape 时长是否过高。
- TSDB 磁盘占用。
- `/data/prometheus` 是否接近容量上限。
- 是否采集了过高基数标签。

## 参考资料

- Prometheus 安装文档：https://prometheus.io/docs/prometheus/latest/installation/
- Prometheus 配置文档：https://prometheus.io/docs/prometheus/latest/configuration/configuration/
