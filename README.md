# Hi, I'm Ma Mingyuan

Java backend developer focused on financial business systems, credit workflows, and reliable enterprise applications.

I build backend modules that sit close to real business processes: loan applications, collateral management, workflow approvals, pricing validation, data consistency checks, and cross-system integration. My strongest experience is in banking and credit-related systems, where correctness, traceability, and careful change control matter as much as feature delivery.

## What I Work On

- Java backend development with Spring Boot, Spring Cloud, MyBatis, MySQL, Redis, Nacos, OpenFeign, and Gateway.
- Financial credit systems, including online loan workflows, collateral management, approval processes, and compliance-oriented validation.
- Workflow-heavy business modules: submit, retrieve, return, cancel, final approval, state rollback, field echo, and front-backend linkage.
- Data correctness and troubleshooting: dynamic SQL, transaction behavior, Redis idempotency, audit data, request tracing, and root-cause analysis.
- Practical engineering collaboration across frontend, QA, business, and backend teams.

## Recent Engineering Focus

### Banking Credit And Collateral Systems

I have worked on Java backend modules for banking credit and collateral-management scenarios, including collateral registration, copy, change, other-rights change, transfer, valuation review, ownership maintenance, and workflow integration.

This work trained me to think beyond isolated APIs. A small backend change in a financial system often touches page state, workflow callbacks, mapper conditions, data migration, approval rollback, and business audit requirements. I enjoy this kind of work because it rewards careful reasoning and disciplined debugging.

### Online Loan And Interest-Rate Business

I participated in backend development for corporate online-loan business modules, including credit process support, loan-use management, dynamic pricing validation, permission controls, and historical audit data.

Some of the engineering patterns I have practiced:

- Redis + MySQL storage for current-state cache and historical traceability.
- Redis `SETNX` idempotency for duplicate-submit prevention.
- Custom annotations and AOP for business-rule validation.
- Scheduled synchronization and schema evolution with Flyway.
- MyBatis dynamic SQL and rule-based business classification.

## Tech Stack

```text
Java / Spring Boot / Spring Cloud / MyBatis / MySQL / Redis
Nacos / OpenFeign / Gateway / Spring Security / AOP / Flyway
Swagger / Vue2 / Axios / CEMS Workflow / SQL Troubleshooting
```

## Engineering Style

I prefer building software with clear business boundaries, traceable data behavior, and low-risk changes. I care about whether a module can survive real workflow branches, rollback scenarios, empty-value updates, repeated submissions, and cross-team integration.

My current direction is to grow into a Java backend engineer who understands both business complexity and system reliability, especially in finance, credit, and enterprise workflow systems.

## Selected Project Notes

- **Credit collateral management system**: collateral workflow modules, approval-state handling, field echo, dynamic SQL troubleshooting, and front-backend integration.
- **Corporate online-loan platform**: interest-rate pricing validation, permission control, idempotency, audit data storage, and business-field rule matching.
- **XiYuNote**: a university graduation project for note management, covering JWT authentication, note CRUD, category management, MyBatis persistence, pagination, and Markdown rendering.

## Currently Interested In

- Java backend engineering
- Financial technology and credit systems
- Enterprise workflow systems
- Data consistency and reliability
- Backend troubleshooting and maintainable module design
