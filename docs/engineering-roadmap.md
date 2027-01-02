# Engineering portfolio roadmap

These ten project proposals are planned, **not implemented**. Each is a separate engineering case study with a concrete user problem, verifiable acceptance criteria, and a deliberate scope. Build one at a time; publish only when its documented checks pass. Use simulated data and public sample inputs, not employer systems, private datasets, or real credentials.

| Priority | Project | Purpose and proposed stack | Minimum credible evidence |
| --- | --- | --- | --- |
| 1 | **StockGuard** | Prevent overselling in concurrent inventory reservations. Java, Spring Boot, PostgreSQL, Testcontainers. | A repeatable concurrent reservation test proves stock never becomes negative; rollback, expiry and duplicate-request tests; OpenAPI contract. |
| 2 | **CloudFoundry Blueprint** | Reproducible secure AWS application infrastructure. Terraform, IAM, VPC, ECS or EC2, RDS. | Terraform validation, least-privilege design, cost assumptions, teardown instructions, static security checks; deploy only in an approved sandbox. |
| 3 | **TraceLab** | Diagnose latency and failures across two services. OpenTelemetry, Prometheus, Grafana, Node.js or Python. | Docker Compose demo, trace propagation, intentional failure injection, a documented alert and investigation runbook. |
| 4 | **TenantDesk** | Help small teams manage requests with strict tenant isolation. NestJS, React, PostgreSQL. | Cross-tenant denial tests, role authorization matrix, migrations, accessible UI, audit events and documented threat model. |
| 5 | **SupplyChain CI** | Verify open-source application artifacts before release. Docker, GitHub Actions, SBOM, Trivy, dependency review. | Reproducible CI, deliberately failing fixtures, signed/provenance-attested release if supported, no secrets committed. |
| 6 | **MeterWorks** | Aggregate usage events into auditable subscription statements (simulated billing). PostgreSQL, Python, FastAPI. | Deduplication, time-window boundary tests, exact decimal math and reconciliation report; no actual payments. |
| 7 | **SignalStream** | Ingest simulated IoT messages and handle intermittent devices. MQTT, Python, TimescaleDB or PostgreSQL. | Synthetic device generator, schema checks, duplicate/out-of-order handling, documented retention, replay test and dashboard. |
| 8 | **InsightBoard** | Accessible operational analytics with explainable filtering. Next.js, TypeScript, typed API, PostgreSQL. | Keyboard navigation, responsive layout, empty/error states, Playwright scenarios, measured local accessibility and performance results. |
| 9 | **FieldSync** | Capture inspection records when a device is offline and merge on reconnect. PWA, IndexedDB, Node.js, PostgreSQL. | Offline-to-online end-to-end test, deterministically handled conflicts, versioned records, user-visible sync status, safe retry. |
| 10 | **QuotaGate** | Protect service endpoints against accidental traffic bursts. Go or Node.js, Redis, HTTP middleware. | Deterministic clock tests for limits and recovery, concurrent requests, bounded storage, clearly documented failure policy and reproducible load test. |

## Definition of done

- A small, working vertical slice solving the stated problem, with setup from a fresh clone.
- README: problem, features, architecture diagram, real screenshots or reproducible CLI examples, setup, test commands, design trade-offs and limitations.
- Meaningful edge-case, unit and integration tests; UI end-to-end tests when appropriate.
- CI runs checks automatically, configuration is explicit, sample data is synthetic, secrets are excluded.
- Use issues, small commits, pull requests and code review; no fake metrics, contribution history or claims of production adoption.
- Pin only the strongest finished work. Be able to explain, run, debug and extend the code during an interview.
