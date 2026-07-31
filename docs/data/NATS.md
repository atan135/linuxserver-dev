# NATS

更新时间：2026-07-31

NATS 是本项目的服务间事件总线，负责低延迟事件发布订阅、服务状态广播和异步通知。它不进入玩家实时输入、战斗 tick 或房间帧同步主链路。

## 已验证现网边界

NATS 容器位于 `myserver_internal`，`4222/tcp`、`8222/tcp` 和集群端口 `6222/tcp`
均没有主机发布。13:55 的内部运行时查询显示 JetStream 没有配置键，`/jsz` 为
`0` 个 stream；当前按 Core NATS 使用，不能把它当作持久业务队列或备份来源。
连接与管理操作需要受保护的 NATS 凭据，本文件不记录 URL、token 或 CLI context。

## 用途

- 跨服务事件发布订阅。
- 服务状态广播。
- 异步通知。
- 若经独立设计和恢复演练批准，未来可使用 JetStream 承载需要持久化、可重放、可确认的事件流。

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

生产 Compose 由 MyServer release bundle 提供，不公网开放 `4222/tcp`、`8222/tcp`
或 `6222/tcp`。下例仅用于未来启用 JetStream 的隔离设计，不是当前生产配置：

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

未来 JetStream 的 `nats.conf` 示例：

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

启用 JetStream 后必须由 release record 固定存储目录、容量、保留、备份和恢复
演练；当前 Docker 命名卷存在不等于 JetStream 或可恢复消息已启用。

## 基础使用

NATS 未发布主机端口，且认证凭据受保护。巡检应从受控的 release 容器网络或批准的
运维客户端执行，并使用不写入历史的凭据来源；不要假定宿主机
`127.0.0.1:4222` 可访问。

容器内查看日志：

```bash
docker compose logs --tail=200 -f nats
```

HTTP 监控端点只允许 internal 网络中的受控客户端访问；`/varz`、`/connz`、`/jsz`
的输出不应直接存入 Git 或工单，因为可能含运行拓扑和连接元数据。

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
