# Yasser Khiat

**Full-stack software developer · Backend engineering · Cloud & DevOps**

I build business applications with a focus on clear APIs, reliable data models, maintainable interfaces and repeatable deployments. I hold a bachelor's degree and currently work in data operations while continuing to develop software engineering projects.

Based in Morocco · Open to junior software engineering, backend and cloud/DevOps opportunities, including relocation.

[**Portfolio**](https://yasserkhiat.vercel.app/) · [**LinkedIn**](https://www.linkedin.com/in/yasser-khiat-5042742b4/) · [**Email**](mailto:khiatyasser1@gmail.com)

---

## Selected engineering work

| Project | What it demonstrates | Technologies |
| --- | --- | --- |
| **[OpsLedger](https://github.com/YasserKhiat/opsledger)** | Incident lifecycle, transactional audit history, derived service health and tested HTTP API | Node.js, TypeScript, SQLite, Docker, GitHub Actions |
| **[Restaurant ERP](https://github.com/YasserKhiat/erp-backend)** | Multi-domain restaurant operations, role-aware REST APIs, data migrations and internal events | NestJS, TypeScript, PostgreSQL, Prisma, Docker |
| **[ERP customer portal](https://github.com/YasserKhiat/erp-front-end-client)** | Customer-facing order and reservation workflows, typed API integration and responsive UI | React, TypeScript, Vite, React Query |
| **[ERP staff back office](https://github.com/YasserKhiat/erp-frontend-backoffice)** | Operational dashboards, inventory, finance and staff workflows; role-aware navigation | React, TypeScript, Recharts, Zustand |
| **[Book Store](https://github.com/YasserKhiat/book-store)** | Full-stack catalog, ordering and authentication with a containerized application | React, Express, MongoDB, Nginx, Docker |
| **[DevSecOps Lab](https://github.com/YasserKhiat/devsecops-lab)** | Security-scanning pipeline and security remediation exercises | Python, Flask, GitHub Actions, Docker, CodeQL, Bandit, Trivy |
| **[Spring Commerce](https://github.com/YasserKhiat/e-commerce-poo)** | Layered Java application with server-rendered storefront and administration | Java, Spring Boot, Spring Security, JPA, MySQL |

### Inside the Restaurant ERP

```mermaid
flowchart LR
    C[Customer portal] --> API[NestJS REST API]
    S[Staff dashboard] --> API
    API --> AUTH[JWT and role guards]
    API --> D[Domain services]
    D --> DB[(PostgreSQL / Prisma)]
    D --> E[Internal events]
    E --> N[Notifications and follow-up workflows]
```

This is a multi-repository team project. The component READMEs explain how the services fit together; development and validation status is documented per repository.

## Technical toolkit

| Area | Technologies |
| --- | --- |
| Languages | JavaScript, TypeScript, PHP, Python, Java, SQL |
| Backend | Node.js, NestJS, Express, Laravel, REST, authentication |
| Frontend | React, Next.js, Tailwind CSS |
| Data | PostgreSQL, MySQL, MongoDB, Prisma |
| Delivery | Docker, Docker Compose, GitHub Actions, AWS, Linux |
| Engineering practices | API contracts, testing, code review, CI, security scanning |

## Further work

- [Social Media App](https://github.com/YasserKhiat/SocialMediaApp) — earlier full-stack learning project.
- [Alternate ERP back-office UI](https://github.com/YasserKhiat/erp-front-end) — separate React/TypeScript implementation.

I value readable code, reproducible setups, honest project documentation and continuous improvement.
