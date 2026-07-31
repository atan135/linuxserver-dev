# linuxserver-dev

本仓库用于维护游戏服务器后台的服务器建设、部署、运维、安全和容量规划文档。

应用源码仓库：

- [atan135/myserver.git](https://github.com/atan135/myserver.git)

当前仓库不直接承载游戏业务源码，重点记录云服务器和基础设施层面的决策、配置、清单和后续执行路线。

## 当前定位

当前服务器定位为：

- 开发服
- 灰度服
- 首个小规模单区节点

当前主要技术决策：

- 操作系统：Ubuntu 24.04 LTS
- 部署方式：Docker Compose 为主，裸机只负责系统、安全、Docker daemon、磁盘和内核参数
- 公网游戏入口：`game-proxy`，当前使用 Docker bridge `edge` 网络并发布 `4000/udp`
- 主业务数据库：PostgreSQL（一个控制库和五个业务库）
- 缓存与协调：Redis
- 内部消息：NATS
- 监控日志目标：Prometheus、node_exporter、Grafana、Loki、Grafana Alloy；现网仅确认内部 `metrics-collector`，其余组件尚未验证部署
- 备份：PostgreSQL、配置、部署脚本和关键状态必须支持异机恢复

## 文档入口

- [docs/README.md](docs/README.md)：文档目录索引和维护规则
- [docs/ops/服务器配置.md](docs/ops/服务器配置.md)：当前云服务器配置、安全基线、端口规划和待办清单
- [docs/ops/核心软件清单.md](docs/ops/核心软件清单.md)：核心软件用途、安装顺序和分软件文档入口
- [AGENTS.md](AGENTS.md)：给 AI 协作者和自动化代理看的项目工作规则

## 目录结构

```text
docs/
  ops/             # 服务器状态、巡检、故障、备份恢复
  deploy/          # Docker Compose、环境变量、发布回滚
  security/        # SSH、防火墙、安全组、密钥、权限
  data/            # PostgreSQL、Redis、NATS、迁移与备份
  observability/   # Prometheus、Grafana、Loki、日志和告警
  capacity/        # 压测、容量规划、瓶颈分析
  checklists/      # 上线、变更、回滚、事故清单
infra/             # 单机阶段 Docker Compose 基础设施部署模板
scripts/           # 后续放服务器初始化、部署、巡检脚本
```

## 维护原则

- 文档中的“当前状态”和“目标设计”必须分开写。
- 涉及服务器真实状态的结论，需要用巡检命令确认后再标记完成。
- 不提交密码、token、私钥、数据库连接串或完整云厂商凭据。
- 应用业务设计、协议和源码内部实现优先放在 `atan135/myserver.git` 的 `docs/` 中。
- 本仓库只保留部署、运维和基础设施视角需要长期维护的内容。
