# Redis

更新时间：2026-05-21

Redis 是本项目的缓存和短期状态组件。它不替代 PostgreSQL 的权威持久化，也不替代 NATS 的服务间事件总线。

## 用途

- 登录 session、ticket、短期 token。
- 热点配置和缓存。
- 限流计数。
- 在线状态的短期索引。
- 排行榜和临时积分榜。
- 服务注册、短期协调和简单分布式锁。

## 不适合承载

- 账号、资产、订单等权威数据。
- 需要复杂事务和长期审计的数据。
- 大规模可靠消息流；这类需求由 NATS JetStream 或数据库任务表承担。

## 部署方式

推荐 Docker Compose 部署，不公网开放 `6379/tcp`：

```yaml
services:
  redis:
    image: redis:7
    restart: unless-stopped
    command:
      - redis-server
      - /usr/local/etc/redis/redis.conf
    volumes:
      - ./redis/redis.conf:/usr/local/etc/redis/redis.conf:ro
      - /data/redis:/data
    networks:
      - internal
    ulimits:
      nofile:
        soft: 524288
        hard: 524288
```

基础 `redis.conf` 示例：

```conf
bind 0.0.0.0
protected-mode yes
port 6379
dir /data
appendonly yes
appendfsync everysec
maxmemory 1gb
maxmemory-policy allkeys-lru
```

如果 Redis 只做纯缓存，可关闭 AOF 并接受重启后丢失；如果承载排行榜、在线状态恢复等业务状态，建议启用 AOF 或 RDB 并纳入备份。

## 基础使用

```bash
docker compose exec redis redis-cli ping
docker compose exec redis redis-cli info
docker compose exec redis redis-cli slowlog get 10
docker compose exec redis redis-cli client list
```

查看内存：

```bash
docker compose exec redis redis-cli info memory
```

查看 key 数：

```bash
docker compose exec redis redis-cli dbsize
```

## 备份

如果 Redis 承载可重建缓存，不做数据备份也可以，但需要确保业务能自动重建。

如果 Redis 承载排行榜、限时活动状态等需要保留的数据：

- 启用 AOF 或 RDB。
- 备份 `/data/redis`。
- 恢复演练时验证业务能读取恢复后的状态。

## 巡检重点

- `used_memory` 与 `maxmemory`。
- `evicted_keys` 是否持续增长。
- `blocked_clients`。
- `slowlog`。
- key 过期策略是否符合业务预期。
- `6379/tcp` 是否没有公网暴露。

## 参考资料

- Redis 官方镜像：https://hub.docker.com/_/redis
