# Caddy

更新时间：2026-05-21

Caddy 是本项目的 HTTP(S) 入口和反向代理。它负责自动申请和续期 TLS 证书，并把公网 HTTP/WebSocket 流量转发到内部服务。

## 用途

- 对外提供 HTTPS。
- 自动管理证书。
- 反向代理登录 API、管理后台、公告、邮件等 HTTP 服务。
- 作为 Grafana 等管理入口前置代理。

## 本项目职责

- 监听公网 `80/tcp` 和 `443/tcp`。
- 将 `api.<domain>` 转发到内部业务 API。
- 将 `admin.<domain>` 转发到后台管理服务。
- 将 `grafana.<domain>` 转发到内部 Grafana，并在生产前配合访问控制。
- 不处理 `game-proxy` 的 KCP/UDP 链路；游戏 UDP 入口直接由 `game-proxy` 绑定宿主机端口。

## 推荐部署方式

当前方案默认容器化部署 Caddy：

```yaml
services:
  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./caddy/Caddyfile:/etc/caddy/Caddyfile:ro
      - /data/caddy/data:/data
      - /data/caddy/config:/config
    networks:
      - internal
```

首次部署前创建目录：

```bash
sudo mkdir -p /data/caddy/{data,config}
sudo chown -R gameops:gameops /data/caddy
```

## Caddyfile 示例

以下域名为占位示例，实际使用前替换成真实域名：

```caddy
api.example.com {
  reverse_proxy auth-http:3000
}

admin.example.com {
  reverse_proxy admin-web:80
}

grafana.example.com {
  reverse_proxy grafana:3000
}
```

如果管理后台暂未接入 VPN、IP allowlist 或 Zero Trust，不建议直接开放到公网。

## 裸机安装备选

如果后续选择让 Caddy 直接作为 systemd 服务运行，可使用官方 apt 仓库：

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo chmod o+r /usr/share/keyrings/caddy-stable-archive-keyring.gpg
sudo chmod o+r /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install -y caddy
```

裸机方式适合极简入口层，但会让配置和容器化部署边界变得不一致。当前优先使用 Compose。

## 常用命令

容器方式：

```bash
docker compose ps caddy
docker compose logs --tail=200 -f caddy
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

裸机方式：

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
sudo journalctl -u caddy -n 200 --no-pager
```

## 巡检重点

- `80/tcp`、`443/tcp` 是否只由 Caddy 占用。
- 证书是否成功签发和续期。
- `Caddyfile` 是否可 validate。
- 管理后台、Grafana 是否有访问控制。
- `game-proxy` UDP 入口没有误接到 Caddy。

## 参考资料

- Caddy 安装文档：https://caddyserver.com/docs/install
- Caddy reverse_proxy 文档：https://caddyserver.com/docs/caddyfile/directives/reverse_proxy
