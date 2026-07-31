# 文档目录

本文档目录用于维护游戏服务器后台的部署、运维、安全、监控和发布资料。应用源码本身的协议、业务设计和模块实现文档应优先放在源码仓库 `atan135/myserver.git` 内；本仓库主要记录服务器与基础设施层面的内容。

根目录 [README.md](../README.md) 是给人看的项目总入口；根目录 [AGENTS.md](../AGENTS.md) 是给 AI 协作者看的工作规则；本文档是 `docs/` 内部的索引和分层说明，需要保留。

## 当前文档

| 文档 | 用途 |
| --- | --- |
| [ops/服务器配置.md](ops/服务器配置.md) | 云服务器基础配置、安全基线、端口规划、部署方式和待办清单 |
| [ops/核心软件清单.md](ops/核心软件清单.md) | 需要安装的核心软件、用途、部署方式和分软件文档入口 |
| [ops/docker-snapshots/2026-07-31T103852+0800/README.md](ops/docker-snapshots/2026-07-31T103852+0800/README.md) | Docker 配置、活动发布文件和运行态的脱敏快照 |
| [ops/docker-snapshots/2026-07-31T120309+0800/README.md](ops/docker-snapshots/2026-07-31T120309+0800/README.md) | PostgreSQL 容量、服务发现、socket、备份和观测边界的只读复核 |
| [ops/docker-snapshots/2026-07-31T135537+0800/README.md](ops/docker-snapshots/2026-07-31T135537+0800/README.md) | 主机、活动 release、Compose、NATS、Caddy 与备份边界的只读复核 |
| [deploy/本地构建与服务器初始化.md](deploy/本地构建与服务器初始化.md) | Windows 本地构建准备、镜像发布约束和云主机首次启动流程 |
| [ops/README.md](ops/README.md) | 运维文档分组说明 |
| [deploy/README.md](deploy/README.md) | 部署文档分组说明 |
| [security/README.md](security/README.md) | 安全文档分组说明 |
| [data/README.md](data/README.md) | 数据组件文档分组说明 |
| [observability/README.md](observability/README.md) | 监控日志文档分组说明 |
| [capacity/README.md](capacity/README.md) | 压测容量文档分组说明 |
| [checklists/README.md](checklists/README.md) | 检查清单文档分组说明 |
| [checklists/生产发布与数据库变更清单.md](checklists/生产发布与数据库变更清单.md) | 生产发布、五库迁移与上线准入清单 |
| [checklists/PostgreSQL恢复演练清单.md](checklists/PostgreSQL恢复演练清单.md) | PostgreSQL 隔离恢复演练清单 |

## 建议结构

```text
docs/
  README.md
  ops/
    服务器配置.md
    核心软件清单.md
    巡检手册.md
    故障处理.md
    备份恢复.md
  deploy/
    部署架构.md
    Docker-Compose.md
    Docker.md
    Caddy.md
    环境变量.md
    发布回滚.md
  security/
    安全基线.md
    SSH与访问控制.md
    密钥与凭据.md
  data/
    PostgreSQL.md
    MariaDB.md      # 历史参考，不是当前规范
    Redis.md
    NATS.md
    数据迁移.md
  observability/
    Prometheus.md
    Node-Exporter.md
    Grafana.md
    Loki.md
    Grafana-Alloy.md
    监控指标.md
    日志规范.md
    告警规则.md
  capacity/
    压测方案.md
    容量规划.md
  checklists/
    上线前检查清单.md
    变更前检查清单.md
    事故后复盘模板.md
```

## 分层原则

- `ops/`：记录真实服务器状态、巡检、故障处理、备份恢复和日常运维。
- `deploy/`：记录部署架构、Docker Compose、环境变量、发布、回滚和目录规划。
- `security/`：记录 SSH、防火墙、安全组、密钥、凭据、权限和生产加固要求。
- `data/`：记录 PostgreSQL、Redis、NATS 等数据组件的初始化、备份、恢复和迁移。
- `observability/`：记录 Prometheus、node_exporter、Grafana、Loki、Grafana Alloy、日志字段、指标和告警规则。
- `capacity/`：记录压测方案、容量基线、瓶颈分析和扩容策略。
- `checklists/`：记录上线、变更、回滚、事故处理等可执行检查清单。

## 维护规则

- 事实状态和目标设计分开写，避免把“计划”误认为“已生效”。
- 服务器真实状态以巡检命令输出为准，确认后再标记完成。
- 涉及公网 IP、密钥、密码、token、数据库连接串的内容不要直接提交。
- 文档路径使用英文目录，文件名可以使用中文，便于阅读和检索。
- 应用业务协议、服务内部实现和源码级设计优先维护在 `atan135/myserver.git` 的 `docs/` 中，本仓库只记录部署与运维视角需要引用的结论。
