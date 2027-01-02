# Engineering project catalog

Eighteen independent, AI-assisted reference implementations for portfolio evaluation and technical discussion. Each is scoped to a working, reproducible engineering problem rather than a claim of production deployment. All examples use synthetic data. Follow each repository’s README for setup, tests, architecture, and limitations.

## Flagship engineering systems

| Project | Stack | Demonstrated engineering evidence |
| --- | --- | --- |
| [LedgerBridge](https://github.com/YasserKhiat/ledgerbridge) | Java / Spring Boot / PostgreSQL / Flyway | Double-entry SQL constraints, concurrent posting, reversals, reconciliation and recoverable worker leases |
| [ServiceAtlas](https://github.com/YasserKhiat/service-atlas) | TypeScript / Node.js / SQLite / Docker | Dependency graph algorithms, optimistic catalog updates, risk reports and browser E2E |
| [ReleasePilot](https://github.com/YasserKhiat/releasepilot) | Python / SQLite / Docker | Policy-gated release simulation, role-specific commands, recoverable retries, audit export and browser E2E |
| [SearchGrid](https://github.com/YasserKhiat/searchgrid) | TypeScript / Node.js / SQLite FTS5 | Scoped full-text retrieval, BM25, optimistic index mutations and browser E2E |
| [AccessWeave](https://github.com/YasserKhiat/accessweave) | Go / REST / CLI | RBAC inheritance, attribute comparisons, deterministic deny-overrides, concurrent evaluation and versioned decision diff |

## Backend & distributed systems

| Project | Stack | Demonstrated engineering evidence |
| --- | --- | --- |
| [StockGuard](https://github.com/YasserKhiat/stockguard) | Java / Spring Boot / PostgreSQL | Concurrent stock holds; real PostgreSQL, expiry and idempotency tests; OpenAPI |
| [RelayQueue](https://github.com/YasserKhiat/relayqueue) | Node.js / TypeScript / SQLite | Durable webhook delivery, retries, signed requests, leases and dead letters |
| [QuotaGate](https://github.com/YasserKhiat/quotagate) | Node.js / TypeScript / Redis | Atomic Redis quota enforcement, fail-closed policy and cross-client concurrency |
| [TenantDesk](https://github.com/YasserKhiat/tenantdesk) | Node.js / SQLite / browser | Tenant-scoped requests, role authorization, audit history and Chromium E2E |

## Cloud, DevOps & reliability

| Project | Stack | Demonstrated engineering evidence |
| --- | --- | --- |
| [CloudFoundry Blueprint](https://github.com/YasserKhiat/cloudfoundry-blueprint) | Terraform / AWS | Mock-provider plans and validation; no live AWS deployment |
| [SupplyChain CI](https://github.com/YasserKhiat/supplychain-ci) | Docker / Trivy / GitHub Actions | Non-root runtime, health check, SBOM and vulnerability gating |
| [TraceLab](https://github.com/YasserKhiat/tracelab) | Node.js / OpenTelemetry / Prometheus | Two-service trace propagation and metrics; optional observability stack |
| [OpsLedger](https://github.com/YasserKhiat/opsledger) | TypeScript / Node.js / SQLite | Incident workflow, service health, and transactionally recorded audit events |

## Data & IoT

| Project | Stack | Demonstrated engineering evidence |
| --- | --- | --- |
| [Data Contract Gate](https://github.com/YasserKhiat/data-contract-gate) | Node.js / TypeScript | Versioned CSV contracts, redacted reports and CI gate |
| [MeterWorks](https://github.com/YasserKhiat/meterworks) | Python / SQLite / Decimal | Simulated usage billing, deduplication, boundaries and reconciliation |
| [SignalStream](https://github.com/YasserKhiat/signalstream) | Python / SQLite / MQTT | Synthetic telemetry, out-of-order handling, replay, optional MQTT |

## Full-stack & frontend

| Project | Stack | Demonstrated engineering evidence |
| --- | --- | --- |
| [InsightBoard](https://github.com/YasserKhiat/insightboard) | TypeScript / browser UI | Reconciled analytics, responsive interface, filtering and Chromium E2E |
| [FieldSync](https://github.com/YasserKhiat/fieldsync) | TypeScript / PWA / IndexedDB / SQLite | Offline capture, retries, optimistic concurrency and Chromium E2E |

## Evaluation guide

- Start with the README and its architecture diagram; run the documented commands and recorded CI checks.
- Review failure paths, integration tests, and trade-offs rather than counting features or commits.
- For TenantDesk, InsightBoard, FieldSync, ServiceAtlas, ReleasePilot and SearchGrid, the GitHub Actions browser-evidence artifact contains actual screenshots generated in Chromium tests.
- Terraform tests use mocked AWS providers; the optional full TraceLab Compose stack and SignalStream MQTT broker are not independently verified. MeterWorks is a simulated billing ledger, not a payment system.
- AccessWeave is a Go learning reference whose CI runs vet, race-enabled tests, executable examples and a policy-widening gate. SearchGrid uses shared BM25 corpus statistics and must not be treated as adversarial multi-tenant isolation.
- The flagship systems include layered architecture and broader failure-path integration tests; the other systems remain deliberately compact implementations. LedgerBridge and ReleasePilot use simulation data only and do not connect to real payments or deployment systems. No live customer deployments, measured business outcomes or independent production security audits are claimed.

## Collaborative academic work

[Restaurant ERP](https://github.com/YasserKhiat/erp-backend) is a separate academic team project. See the [customer portal](https://github.com/YasserKhiat/erp-front-end-client) and [staff dashboard](https://github.com/YasserKhiat/erp-frontend-backoffice) components; validation and maintenance status differ from the independent reference implementations.
