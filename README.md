# Yasser Khiat

**Software Developer · Backend & Full-Stack · Cloud Engineering**

I build applications and engineering tools for real business problems: reliable APIs, data quality, operational workflows and repeatable delivery. I have a bachelor's degree and professional experience in data operations and software development internships.

Based in Morocco · Open to junior software engineering, backend, full-stack and cloud/DevOps roles, including relocation.

[**Portfolio**](https://yasserkhiat.vercel.app/) · [**LinkedIn**](https://www.linkedin.com/in/yasser-khiat-5042742b4/) · [**Email**](mailto:khiatyasser1@gmail.com)

---

## Flagship engineering systems

| Project | Engineering focus | Stack |
| --- | --- | --- |
| **[LedgerBridge](https://github.com/YasserKhiat/ledgerbridge)** | Double-entry postings, transaction isolation, immutable reversal, reconciliation, leased transactional outbox | Java, Spring Boot, PostgreSQL, Flyway |
| **[ServiceAtlas](https://github.com/YasserKhiat/service-atlas)** | Developer portal, graph algorithms, dependency exposure, versioned catalog and readiness reporting | TypeScript, Node.js, SQLite, Docker |
| **[ReleasePilot](https://github.com/YasserKhiat/releasepilot)** | Canary policy simulator, independent approvals, idempotent commands, audit evidence and rollback | Python, SQLite, Docker, Chromium |
| **[SearchGrid](https://github.com/YasserKhiat/searchgrid)** | Scoped knowledge retrieval, relevance ranking, transactionally maintained indexes and audit evidence | TypeScript, Node.js, SQLite FTS5, Docker |
| **[AccessWeave](https://github.com/YasserKhiat/accessweave)** | Role inheritance, explainable authorization decisions, policy-version change analysis and access-widening gate | Go (learning reference), REST, GitHub Actions |

## Complementary engineering projects

| Project | Engineering focus | Stack |
| --- | --- | --- |
| **[CloudFoundry Blueprint](https://github.com/YasserKhiat/cloudfoundry-blueprint)** | Secure-by-default AWS infrastructure, repeatable plans and cost-aware teardown | Terraform, AWS, GitHub Actions |
| **[FieldSync](https://github.com/YasserKhiat/fieldsync)** | Offline PWA, versioned synchronization, conflict handling and browser E2E tests | TypeScript, IndexedDB, SQLite |
| **[Data Contract Gate](https://github.com/YasserKhiat/data-contract-gate)** | Data quality contracts, redacted validation reports and deterministic pipeline gates | TypeScript, Node.js, GitHub Actions |

The independent reference projects are AI-assisted and designed for study, reproducible local evaluation and discussion of engineering trade-offs. Their READMEs document architecture, commands, automated tests and limits. The restaurant ERP is a collaborative academic project; its component repositories have differing validation and maintenance status.

[**Browse the complete engineering catalog →**](docs/engineering-roadmap.md) — eighteen independent reference projects, grouped by engineering discipline.

### Restaurant ERP — one system, three components

```mermaid
flowchart LR
    C[Customer portal] --> API[NestJS REST API]
    S[Staff dashboard] --> API
    API --> AUTH[JWT and role guards]
    API --> D[Domain services]
    D --> DB[(PostgreSQL / Prisma)]
    D --> E[Internal events]
```

- [Backend API](https://github.com/YasserKhiat/erp-backend)
- [Customer portal](https://github.com/YasserKhiat/erp-front-end-client)
- [Staff dashboard](https://github.com/YasserKhiat/erp-frontend-backoffice)

## Technical toolkit

| Area | Technologies |
| --- | --- |
| Languages | JavaScript, TypeScript, PHP, Python, SQL; developing Java |
| Backend | Node.js, NestJS, Express, Laravel, REST, authentication |
| Frontend | React, Next.js, Tailwind CSS |
| Data | PostgreSQL, MySQL, MongoDB, SQLite, Prisma |
| Delivery | Docker, GitHub Actions, AWS, Linux |
| Practices | API contracts, automated testing, code review, security-conscious configuration, reproducible builds |

I value readable code, repeatable setups, honest documentation and continuous improvement.
