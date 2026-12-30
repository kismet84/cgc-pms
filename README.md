[中文](README.md) | [English](README.en.md)

# CGC-PMS

CGC-PMS 是面向建筑工程总包项目全过程管理的前后端分离系统。系统以项目履约为主线，覆盖合同、成本、供应链、资金、现场管理和经营治理，并保留可审计的业务事实与过程留痕。

## 当前代码基线

| 项目 | 当前基线 |
| --- | --- |
| 发布线 | v1.6 开发版本已启动（不代表生产发布） |
| 后端 | `1.6.0-SNAPSHOT`（Java 21、Spring Boot 3.5.16） |
| 正式前端 | `1.6.0-dev.0`（`frontend-admin-v2`，共享 `packages/frontend-contracts`） |
| Legacy 归档 | `archive/v1.6/frontend-admin-legacy`（仅历史回滚与迁移取证） |
| 数据库迁移 | 以 `backend/src/main/resources/db/migration/` 中最高版本为准；H2 迁移用于本地兼容与测试 |
| 迁移结果 | 87 条命名路由全部由新版承接；台账 `V2_ACCEPTED=87`、`LEGACY_ONLY=0`、`V2_SOURCE_AVAILABLE=0` |
| 切换边界 | 仓库、本地入口和 CI 已切换到新版；不代表目标环境或生产已发布 |
| 交付原则 | 历史测试、审计和上线结论不替代当前分支的验证结果 |

当前治理基线：第93条主线已完成项目成员 API 审计字段与同根写入边界整改、本地 G0～G5 验证和受保护实现合并；以[第93条计划](docs/plans/第93条主线-项目成员API审计字段防篡改与同根写入边界整改任务计划书.md)及[质量报告](docs/quality/2026-08-13-issue-093-项目成员API审计字段与写入边界整改.md)为事实载体，不代表生产发布。

## 核心能力范围

错误监控为可选接入：后端通过 `SENTRY_DSN`、前端构建通过 `VITE_SENTRY_DSN` 启用；空值默认禁用。环境与版本使用对应 `SENTRY_ENVIRONMENT` / `SENTRY_RELEASE`（前端加 `VITE_` 前缀）。禁止将实际凭据写入仓库；接入不代表任何非本地环境已部署。治理规则的授权边界、门禁适用性与通知开关范围见仓库规则及[长任务门禁手册](docs/manuals/codex-long-task-gate.md)。

Sentry错误事件包含原始异常正文与堆栈。关闭默认PII及HTTP Body采集不等于对任意异常文本自动脱敏；启用前应确认接收方与数据策略，业务异常不得拼入密码、令牌等秘密。现有 `/client-errors` 仍只接收来源、类型和加盐指纹；前端Sentry捕获统一经过该上报器的去重与限流，不另启用SDK自动回调捕获。

| 领域 | 覆盖能力 |
| --- | --- |
| 项目履约 | 项目与组织、计划/WBS、现场日报、技术管理、质量安全、变更签证、竣工收尾 |
| 合约与经营 | 投标成本、合同、目标成本与动态利润、成本、收入回款、分包计量/结算/付款、发票 |
| 供应链与库存 | 采购申请与订单、到货验收、库存、领料退料、同项目跨仓调拨、供应商招采与履约评价 |
| 资金与核算 | 付款、现金日记账、资金计划与预测、会计凭证、期间控制与月结 |
| 过程治理 | 审批、RBAC 权限、通知与预警、审计留痕、驾驶舱、文件与对象存储 |

具体业务边界、已交付闭环与非目标以[业务标准](docs/README.md)、[V1.5开发版本归档](docs/archive/v1.5/README.md)、[第57条正式收口报告](docs/archive/v1.5/quality/第57条主线-CGC-PMS-V1.5开发版本正式收口验收报告-2026-07-29.md)和[项目地图](docs/product-intelligence/project-map.md)为准。

## 技术栈

| 层级 | 当前使用 |
| --- | --- |
| 前端 | Vue 3、TypeScript、Vite、Pinia、共享契约包 |
| 后端 | Java 21、Spring Boot 3、Spring Security、MyBatis-Plus、Flyway |
| 数据与中间件 | MySQL 8、H2、Redis、MinIO |
| 部署与运维 | Docker Compose、Nginx、Spring Actuator、Prometheus 指标 |

## 快速启动

准备好 Docker Desktop，并基于 `deploy/.env.example` 配置本地 `deploy/.env` 后，在仓库根目录运行：

```bat
scripts\start-dev.bat
```

脚本会在缺少后端 JAR 时构建后端，并启动后端、正式前端及开发环境所需容器。手动启动、运行态刷新、环境变量和故障排查见：

- [快速开始](docs/standards/01-快速开始.md)
- [部署运维手册](docs/standards/10-部署运维手册.md)

## 本地访问地址

| 服务 | 地址 |
| --- | --- |
| 正式前端 | http://localhost:5173/ |
| 后端 API | http://localhost:8080/api |
| Swagger | http://localhost:8080/api/swagger-ui.html |
| MinIO 控制台 | http://localhost:9001 |
| MySQL | `localhost:3307` |
| Redis | `localhost:6379` |

## 文档入口

- [文档中心](docs/README.md)
- [系统架构](docs/standards/02-系统架构.md)
- [业务模块说明](docs/standards/03-业务模块说明.md)
- [API 契约](docs/standards/06-API契约规范.md)
- [测试规范](docs/standards/09-测试规范.md)
- [部署运维手册](docs/standards/10-部署运维手册.md)
- [安全规范](docs/standards/11-安全规范.md)
- [当前工作焦点](docs/backlog/current-focus.md)
- [项目地图与迭代决策](docs/product-intelligence/README.md)
- [V2 路由迁移台账](docs/ui-v2/route-migration-ledger.md)

## 协作规则

- [AGENTS.md](AGENTS.md)：项目协作、授权、验证与收口规则入口
- [Codex 任务执行策略](docs/standards/codex-task-execution-policy.md)：任务状态、验证、Git 和沟通约定
- 本地执行 `git config core.hooksPath .githooks` 启用版本化 Hook；`pre-commit` 检查暂存改动，`pre-push` 复核实际待推送提交，涉及的 README 或操作手册必须进入同一交付范围

## 验证与交付提醒

- 不复用历史测试数量、覆盖率、审计结论或上线状态作为当前交付证据
- 日型三位业务编号统一经 `CodeGenerationService` 生成：同租户、同日按 `001..999` 递增，软删除记录继续占号，异常历史或容量耗尽时失败关闭
- 资金账户显式绑定 `1001` 或 `1002.01/1002.02/1002.03` 正式总账科目；历史银行账户不再默认归入一般户，须逐户分类后才能生成新凭证
- 管理层驾驶舱经营健康度采用 270° 弧形仪表盘，项目利润排名支持图表/列表切换；目标成本草稿始终由服务端复核项目经理系统角色
- 显式 `long-task-gate` 的 Completion Contract 检查失败后从首项全量复验；仅终态通知恢复不重跑已通过检查
- CI 保留功能分支完整门禁与同 SHA PR 复用；供应链复扫使用不可变 action SHA；临时构建制品使用短保留期，Trivy 不写分支级数据库缓存，checkout 凭据不跨步骤持久化
- 原子备份批次先完整采集 MySQL/MinIO 工具版本，再用 shell 内建提取首行；避免 `pipefail` 下早退管道把已成功备份误判为失败，并由原子性契约与真实恢复演练验真
- 前后端运行态刷新后，以 Docker 健康状态及真实接口、页面可达性作为验收前提，不使用固定等待时间代替验真
- 前端唯一验收入口为 `http://localhost:5173/`；历史 `/v2/` 链接仅作兼容重定向
