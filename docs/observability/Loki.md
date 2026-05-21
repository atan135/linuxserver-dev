# Loki

更新时间：2026-05-21

Loki 是日志聚合和查询后端，负责接收 Grafana Alloy 推送的容器日志、业务日志和系统日志，并供 Grafana 查询。

## 用途

- 集中存储业务服务日志。
- 按服务、环境、容器、主机等标签查询日志。
- 配合 Grafana 做错误排查和事故复盘。
- 后续可从日志派生部分告警。

## 部署方式

推荐 Docker Compose 单机模式部署，不公网开放 `3100/tcp`：

```yaml
services:
  loki:
    image: grafana/loki
    restart: unless-stopped
    command:
      - -config.file=/etc/loki/loki.yml
    volumes:
      - ./loki/loki.yml:/etc/loki/loki.yml:ro
      - /data/loki:/loki
    expose:
      - "3100"
    networks:
      - internal
```

生产前应固定镜像 tag，并按磁盘容量设置保留策略。

## 配置边界

- Loki 不自带完整认证层，不能直接开放公网。
- 查询入口放在 Grafana。
- 写入入口只允许 Alloy 或受信组件访问。
- 日志标签不要放用户 ID、订单号、房间 ID 等高基数字段；这类内容应放日志正文或结构化字段。

## 基础使用

```bash
docker compose ps loki
docker compose logs --tail=200 loki
curl http://127.0.0.1:3100/ready
curl http://127.0.0.1:3100/metrics | head
```

如果没有绑定宿主机端口，通过 Compose 内部网络由 Grafana 和 Alloy 访问 `loki:3100`。

## 与 Alloy 的关系

- Loki 负责存储和查询。
- Grafana Alloy 负责发现、采集、处理并推送日志。
- 本项目不建议继续使用 Promtail 作为新部署默认方案；新日志采集文档使用 Grafana Alloy。

## 巡检重点

- `/data/loki` 磁盘空间。
- 写入速率是否异常。
- 查询是否超时。
- 标签基数是否过高。
- Alloy 是否持续推送日志。
- `3100/tcp` 是否没有公网暴露。

## 参考资料

- Loki 安装文档：https://grafana.com/docs/loki/latest/setup/install/
- Loki Docker/Compose 安装文档：https://grafana.com/docs/loki/latest/setup/install/docker/
