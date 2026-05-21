# Grafana Alloy

更新时间：2026-05-21

Grafana Alloy 是本项目的日志采集和遥测采集代理。当前新部署优先使用 Alloy，不再把 Promtail 作为默认日志采集方案。

## 用途

- 发现 Docker 容器。
- 采集容器日志。
- 给日志添加环境、服务、容器等标签。
- 将日志推送到 Loki。
- 后续可扩展采集 OpenTelemetry 指标、日志和 trace。

## 部署方式

推荐 Docker Compose 部署：

```yaml
services:
  alloy:
    image: grafana/alloy
    restart: unless-stopped
    command:
      - run
      - --server.http.listen-addr=0.0.0.0:12345
      - --storage.path=/var/lib/alloy/data
      - /etc/alloy/config.alloy
    volumes:
      - ./alloy/config.alloy:/etc/alloy/config.alloy:ro
      - /data/alloy:/var/lib/alloy/data
      - /var/run/docker.sock:/var/run/docker.sock:ro
    expose:
      - "12345"
    networks:
      - internal
```

生产前应固定镜像 tag。Alloy UI 不直接开放公网。

## Docker 日志采集示例

`config.alloy` 示例：

```alloy
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

discovery.relabel "containers" {
  targets = []

  rule {
    source_labels = ["__meta_docker_container_name"]
    regex         = "/(.*)"
    target_label  = "container"
  }
}

loki.source.docker "containers" {
  host          = "unix:///var/run/docker.sock"
  targets       = discovery.docker.containers.targets
  labels        = {
    platform = "docker",
    env      = "dev",
  }
  relabel_rules = discovery.relabel.containers.rules
  forward_to    = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
```

后续可以把 `env = "dev"` 改为 `gray`、`prod`，并补充 `service`、`instance` 等标签。

## 基础使用

```bash
docker compose ps alloy
docker compose logs --tail=200 alloy
```

如果通过受控入口临时查看 Alloy UI：

```text
http://alloy:12345
```

生产环境不要把 `12345/tcp` 开到公网。

## 巡检重点

- Alloy 是否能读取 Docker socket。
- Loki 写入是否成功。
- 日志标签是否稳定、低基数。
- Alloy 自身是否异常重启。
- `/data/alloy` 是否有足够空间。

## 为什么不用 Docker Loki logging driver 作为默认方案

Docker Loki logging driver 能直接把容器日志发给 Loki，但它与 Docker daemon 的日志路径耦合更强。当前方案优先用 Alloy 做采集和处理，便于统一日志标签、扩展采集来源，并降低日志后端异常时对业务容器的影响。

## 参考资料

- Grafana Alloy Docker 安装文档：https://grafana.com/docs/alloy/latest/set-up/install/docker/
- Loki Docker 日志采集说明：https://grafana.com/docs/loki/latest/send-data/docker-driver/
- Loki 快速教程中的 Alloy 示例：https://grafana.com/docs/loki/latest/get-started/quick-start/tutorial/
