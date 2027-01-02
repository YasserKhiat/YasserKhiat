# Yasser Khiat

**Software Developer · Backend & Full-Stack · Cloud Engineering**

I build applications and engineering tools for real business problems: reliable APIs, data quality, operational workflows and repeatable delivery. I have a bachelor's degree and professional experience in data operations and software development internships.

Based in Morocco · Open to junior software engineering, backend, full-stack and cloud/DevOps roles, including relocation.

[**Portfolio**](https://yasserkhiat.vercel.app/) · [**LinkedIn**](https://www.linkedin.com/in/yasser-khiat-5042742b4/) · [**Email**](mailto:khiatyasser1@gmail.com)

---

## Selected engineering projects

| Project | Engineering focus | Stack |
| --- | --- | --- |
| **[OpsLedger](https://github.com/YasserKhiat/opsledger)** | Incident operations, transactional audit history, service health, tested REST API | TypeScript, Node.js, SQLite, Docker |
| **[Data Contract Gate](https://github.com/YasserKhiat/data-contract-gate)** | Deterministic CSV data validation, versioned contracts, redacted reports and pipeline exit codes | TypeScript, Node.js, GitHub Actions |
| **[RelayQueue](https://github.com/YasserKhiat/relayqueue)** | Durable webhook dispatch, transactional leases, idempotency, signed delivery, bounded retries and dead letters | TypeScript, Node.js, SQLite |
| **[Restaurant ERP](https://github.com/YasserKhiat/erp-backend)** | Multi-domain business application with role-aware APIs, relational data, internal events and two React clients | NestJS, PostgreSQL, Prisma, React, Docker |

The independent reference projects are AI-assisted and designed for study, reproducible local evaluation and discussion of engineering trade-offs. Their READMEs document architecture, commands, automated tests and limits. The restaurant ERP is a collaborative academic project; its component repositories have differing validation and maintenance status.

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

[Planned engineering projects](docs/engineering-roadmap.md) — ideas and acceptance criteria, not yet completed.

I value readable code, repeatable setups, honest documentation and continuous improvement.
