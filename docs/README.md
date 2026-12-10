# GlycoTwin documentation

Source-backed documentation for the five application areas. Implementation statements link to their owning source, tests, configuration or original research report. The Markdown pages are descriptive snapshots; source code remains authoritative.

| Area | Index | Coverage |
| --- | --- | --- |
| Overview | [System overview](overview/README.md) | Components, versions and integrations |
| Architecture | [Architecture](architecture/README.md) | Trust boundaries, deployment and data flows |
| Backend | [Backend modules](backend/modules/README.md) | API module ownership and key services |
| Frontend | [Doctor dashboard](frontend/README.md) | Pages, state, proxy and AI workspace |
| Mobile | [Patient Android app](mobile/README.md) | App layers, Health Connect and setup |
| Wearable | [Wear OS companion](wearable/README.md) | Sensors, Data Layer messages and setup |
| ML | [Research and inference](ml/README.md) | Pima service and separate NHANES work |
| Database | [Database and migrations](database/README.md) | Entities, constraints and migration sequence |
| API | [REST and WebSocket contracts](api/README.md) | Routes, authorization, payload examples |
| Infrastructure | [Build and deployment](infrastructure/README.md) | Vercel, API hosting, storage and Android CI |
| Security | [Security boundaries](security/README.md) | Implemented controls and limitations |
| Testing | [Validation guide](testing/README.md) | Test suites, typechecks and builds |
| Benchmarks | [Research evaluation](benchmarks/README.md) | Reported results and interpretation limits |
| Guides | [Developer guides](guides/README.md) | Local setup and common workflows |
| Project | [Status and roadmap](project/README.md) | Verified, conditional, simulated and planned |
| Assets | [Screenshots and media](assets/README.md) | Existing assets and reviewed placeholders |

Existing material retained and indexed: [architecture diagram](architecture/system-architecture.md), [API overview](api/api-overview.md), [database schema notes](database-schema.md), and [development guide](development/development-guide.md). Research source reports remain under [`apps/ml-service/research`](../apps/ml-service/research/README.md) and [`apps/ml-service/experiments/nhanes`](../apps/ml-service/experiments/nhanes/README.md); this index links rather than copies them.

Private account emails, deployment identifiers, billing details and unresolved security findings belong only in the git-ignored `docs/private/` directory. Do not place secrets or patient data in tracked documentation.