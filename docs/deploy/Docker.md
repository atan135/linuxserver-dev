# Docker Engine

更新时间：2026-05-21

Docker Engine 是本项目的容器运行时。当前阶段使用 Docker Compose 做单机编排，裸机不直接散装运行 MariaDB、Redis、NATS、业务 API 等服务。

## 用途

- 提供容器运行时和镜像管理。
- 隔离基础组件和业务进程的运行环境。
- 简化发布、回滚、依赖管理和日志采集。
- 配合 Compose 在单台云服务器上统一管理基础设施组件。

## 本项目职责

- 运行 Caddy、MariaDB、Redis、NATS、Prometheus、Grafana、Loki、Grafana Alloy 和业务服务。
- 将 Docker 数据目录迁移到 `/data/docker`。
- 通过 Compose 配置 `ulimits`、重启策略、健康检查、网络和卷。
- `game-proxy` 优先使用 `network_mode: host`，减少 UDP/KCP 链路上的 bridge/NAT 影响。

## 安装方式

Ubuntu 24.04 推荐使用 Docker 官方 apt 仓库安装：

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

验证：

```bash
sudo systemctl status docker --no-pager
sudo docker run --rm hello-world
docker compose version
```

如希望 `gameops` 不每次输入 `sudo`，可加入 `docker` 组：

```bash
sudo usermod -aG docker gameops
```

注意：加入 `docker` 组等价于给该用户很高的本机权限，服务器上只应给可信运维用户使用。执行后需要重新登录 SSH 才生效。

## data-root 配置

Docker 默认数据目录是 `/var/lib/docker`，本项目改到 `/data/docker`：

```bash
sudo mkdir -p /data/docker
sudo tee /etc/docker/daemon.json >/dev/null <<'EOF'
{
  "data-root": "/data/docker",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "5"
  }
}
EOF

sudo systemctl restart docker
```

验证：

```bash
docker info | grep -E 'Docker Root Dir|Logging Driver'
```

## 常用命令

```bash
docker version
docker info
docker ps
docker ps -a
docker images
docker logs --tail=200 <container>
docker stats
docker system df
```

清理未使用资源前先确认不会误删仍需回滚的镜像：

```bash
docker system df
docker image prune
```

## 巡检重点

- `Docker Root Dir` 是否为 `/data/docker`。
- 容器是否存在异常重启。
- `/data` 磁盘空间和 inode 是否充足。
- 容器日志是否被限制大小。
- 关键服务是否配置 `restart: unless-stopped` 和健康检查。
- 长连接、数据库、网关服务是否配置 `ulimits.nofile`。

## 参考资料

- Docker Ubuntu 安装文档：https://docs.docker.com/engine/install/ubuntu/
- Docker Compose 文档：https://docs.docker.com/compose/
