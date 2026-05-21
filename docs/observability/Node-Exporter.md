# node_exporter

更新时间：2026-05-21

node_exporter 用于导出 Linux 主机指标，是 Prometheus 采集服务器 CPU、内存、磁盘、网络和内核状态的基础组件。

## 用途

- CPU、load average、steal time。
- 内存、swap、OOM 相关指标。
- 磁盘容量、inode、磁盘 IO。
- 网络吞吐、连接、错误和丢包。
- 文件系统、systemd、内核等主机状态。

## 部署方式

node_exporter 可以容器化，也可以作为 systemd 裸进程。当前单机 Compose 方案可先容器化：

```yaml
services:
  node-exporter:
    image: prom/node-exporter
    restart: unless-stopped
    command:
      - --path.rootfs=/host
    pid: host
    volumes:
      - /:/host:ro,rslave
    expose:
      - "9100"
    networks:
      - internal
```

生产前应固定镜像 tag。`9100/tcp` 不直接开放公网，只允许 Prometheus 抓取。

## 基础使用

```bash
docker compose ps node-exporter
docker compose logs --tail=100 node-exporter
curl http://127.0.0.1:9100/metrics | head
```

如果没有绑定宿主机端口，可让 Prometheus 通过 Compose 网络访问 `node-exporter:9100`。

## Prometheus 配置

```yaml
scrape_configs:
  - job_name: node
    static_configs:
      - targets:
          - node-exporter:9100
```

## 巡检重点

- Prometheus Targets 页面中 `node` 是否 `UP`。
- `/data` 和 `/` 磁盘使用率。
- CPU load 是否持续高于 vCPU 数。
- swap 是否持续增长。
- 网络重传、丢包、错误包是否异常。

## 参考资料

- Prometheus node_exporter 指南：https://prometheus.io/docs/guides/node-exporter/
- node_exporter GitHub：https://github.com/prometheus/node_exporter
