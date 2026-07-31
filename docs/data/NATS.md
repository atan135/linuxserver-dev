# NATS

更新时间：2026-05-21

NATS 是本项目的服务间事件总线，负责低延迟事件发布订阅、服务状态广播和异步通知。它不进入玩家实时输入、战斗 tick 或房间帧同步主链路。

## 用途

- 跨服务事件发布订阅。
- 服务状态广播。
- 异步通知。
- 后续使用 JetStream 承载需要持久化、可重放、可确认的事件流。

## 本项目使用边界

适合 NATS 的事件：

- `player.online`
- `player.offline`
- `room.created`
- `room.closed`
- `match.completed`
- `mail.sent`
- `announce.updated`
- `server.draining`

不使用 NATS 承载：

- 玩家实时输入。
- 战斗 tick。
- 房间帧同步。
- 移动同步。

实时核心链路保持：

```text
client -> game-proxy -> game-server / room runtime
```

状态优先留在内存，结算后再写 PostgreSQL 或发布事件。

## 部署方式

推荐 Docker Compose 部署，不公网开放 `4222/tcp` 和 `8222/tcp`：

```yaml
services:
  nats:
    image: nats:2
    restart: unless-stopped
    command:
      - -c
      - /etc/nats/nats.conf
    volumes:
      - ./nats/nats.conf:/etc/nats/nats.conf:ro
      - /data/nats:/data/nats
    expose:
      - "4222"
      - "8222"
    networks:
      - internal
```

基础 `nats.conf` 示例：

```conf
server_name: myserver-nats
port: 4222

http_port: 8222

jetstream {
  store_dir: "/data/nats/jetstream"
  max_mem_store: 512M
  max_file_store: 10G
}
```

如果当前只需要临时事件总线，可先不开 JetStream；如果使用 JetStream，必须把 `/data/nats` 纳入备份。

## 基础使用

安装 NATS CLI 后可在服务器上巡检：

```bash
nats server check connection --server nats://127.0.0.1:4222
nats server report connections --server nats://127.0.0.1:4222
nats stream ls --server nats://127.0.0.1:4222
```

容器内查看日志：

```bash
docker compose logs --tail=200 -f nats
```

HTTP 监控端点只允许内网或本机访问：

```bash
curl http://127.0.0.1:8222/varz
curl http://127.0.0.1:8222/connz
curl http://127.0.0.1:8222/jsz
```

## 主题命名建议

- 使用小写英文和点分层。
- 按业务域开头，例如 `player.*`、`room.*`、`match.*`、`mail.*`。
- 不把用户输入原文、token、密码写入 subject。
- 高基数数据放 payload，不放 subject。

示例：

```text
player.online
player.offline
room.created
room.closed
match.completed
mail.sent
announce.updated
server.draining
```

## 巡检重点

- 连接数和订阅数。
- 发布和订阅吞吐。
- 慢消费者。
- JetStream 存储占用。
- Consumer lag。
- `4222/tcp`、`8222/tcp` 是否没有公网暴露。

## 参考资料

- NATS Docker 文档：https://docs.nats.io/running-a-nats-service/nats_docker
- NATS 监控文档：https://docs.nats.io/running-a-nats-service/nats_admin/monitoring
