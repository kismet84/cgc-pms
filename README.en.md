[中文](README.md) | [English](README.en.md)

# CGC-PMS

CGC-PMS is a full-process management system for construction general-contracting projects. It follows project delivery from planning and site work through contracts, cost, procurement, funds, and governance, retaining auditable business records along the way. The application has separate frontend and backend components. The Chinese README describes the current v1.6 development baseline and reports 87 named routes migrated to the newer frontend.

## Features

| Domain | Scope |
| --- | --- |
| Project delivery | Projects and organizations, plans and work breakdown structures (WBS), site daily reports, technical management, quality and safety, change records, and project closeout |
| Contracts & cost | Bid costs, contracts, target costs and dynamic profit, costs, revenue and collections, subcontract measurement, settlement and payment, and invoices |
| Supply chain & inventory | Purchase requests and orders, receipt acceptance, inventory, material issues and returns, transfers between warehouses within a project, supplier sourcing and performance evaluation |
| Funds & accounting | Payments, cash journals, funding plans and forecasts, accounting vouchers, period controls, and monthly closing |
| Governance | Approvals, role-based access control (RBAC), notifications and alerts, audit trails, dashboards, files and object storage |

See the [business documentation](docs/README.md) and [project map](docs/product-intelligence/project-map.md) for the detailed scope and boundaries.

## Technology

| Layer | Stack |
| --- | --- |
| Frontend | Vue 3, TypeScript, Vite, Pinia |
| Backend | Java 21, Spring Boot 3, MyBatis-Plus, Flyway |
| Data and services | MySQL 8, Redis, MinIO |

## Quick start

For the documented Windows local setup, install Docker Desktop, copy `deploy/.env.example` to `deploy/.env`, and run this from the repository root:

```bat
scripts\start-dev.bat
```

The script builds the backend JAR if needed and starts the backend, frontend, and local development containers. See the [quick-start guide](docs/standards/01-快速开始.md) for prerequisites, manual startup, and local database initialization. A new database starts without business data and requires an explicitly configured administrator bootstrap as described in the [database baseline guide](docs/database/database-baseline-v215.md). See the [deployment and operations guide](docs/standards/10-部署运维手册.md) for environment configuration and troubleshooting.

### Local addresses

| Service | Address |
| --- | --- |
| Frontend | http://localhost:5173/ |
| Backend API | http://localhost:8080/api |
| Swagger UI | http://localhost:8080/api/swagger-ui.html |
| MinIO console | http://localhost:9001 |
| MySQL | `localhost:3307` |
| Redis | `localhost:6379` |

## Documentation

- [Documentation index](docs/README.md)
- [Architecture](docs/standards/02-系统架构.md)
- [Business modules](docs/standards/03-业务模块说明.md)
- [API contract](docs/standards/06-API契约规范.md)
- [Testing guide](docs/standards/09-测试规范.md)
- [Deployment and operations](docs/standards/10-部署运维手册.md)
- [Security guidelines](docs/standards/11-安全规范.md)
- [Contribution guide](CONTRIBUTING.md)

The [Chinese README](README.md) is the authoritative version for current project status and details.
