# Hi, I'm Ma Mingyuan / 你好，我是马鸣远

Java backend developer focused on financial business systems, credit workflows, and reliable enterprise applications.

我是一名 Java 后端开发者，主要关注金融业务系统、信贷流程、企业级后端模块和可靠性建设。相比单纯写接口，我更喜欢把业务规则、流程状态、数据一致性和系统联调一起想清楚。

I build backend modules that sit close to real business processes: loan applications, collateral management, workflow approvals, pricing validation, data consistency checks, and cross-system integration. My strongest experience is in banking and credit-related systems, where correctness, traceability, and careful change control matter as much as feature delivery.

我参与过银行信贷、押品管理、线上贷款和利率校验相关系统开发，对审批流、字段回显、动态 SQL、幂等控制、历史审计和跨模块排障有比较具体的项目经验。

## What I Work On / 我的主要方向

- Java backend development with Spring Boot, Spring Cloud, MyBatis, MySQL, Redis, Nacos, OpenFeign, and Gateway.
- 使用 Spring Boot、Spring Cloud、MyBatis、MySQL、Redis、Nacos、OpenFeign、Gateway 等技术栈做 Java 后端开发。
- Financial credit systems, including online loan workflows, collateral management, approval processes, and compliance-oriented validation.
- 金融信贷业务系统，包括线上贷款流程、押品管理、审批流转和面向合规的业务校验。
- Workflow-heavy business modules: submit, retrieve, return, cancel, final approval, state rollback, field echo, and front-backend linkage.
- 流程复杂的业务模块，例如提交、撤回、退回、作废、终审、状态回滚、字段回显和前后端联调。
- Data correctness and troubleshooting: dynamic SQL, transaction behavior, Redis idempotency, audit data, request tracing, and root-cause analysis.
- 数据正确性与问题排查，包括动态 SQL、事务行为、Redis 幂等、审计数据、请求链路和根因定位。

## Recent Engineering Focus / 近期工程经验

### Banking Credit And Collateral Systems / 银行信贷与押品管理系统

I have worked on Java backend modules for banking credit and collateral-management scenarios, including collateral registration, copy, change, other-rights change, transfer, valuation review, ownership maintenance, and workflow integration.

我参与过银行信贷押品管理相关模块开发，覆盖押品登记、复制、变更、他项变更、移交、估值重估、权属人维护和工作流接入等场景。

This work trained me to think beyond isolated APIs. A small backend change in a financial system often touches page state, workflow callbacks, mapper conditions, data migration, approval rollback, and business audit requirements. I enjoy this kind of work because it rewards careful reasoning and disciplined debugging.

这类系统让我形成了比较谨慎的工程习惯：一个小改动往往会影响页面状态、流程回调、Mapper 条件、数据迁移、审批回滚和业务审计。金融业务系统不只要求功能能跑，还要求数据可信、流程可追踪、改动可回归。

### Online Loan And Interest-Rate Business / 线上贷款与利率业务

I participated in backend development for corporate online-loan business modules, including credit process support, loan-use management, dynamic pricing validation, permission controls, and historical audit data.

我也参与过对公网贷业务模块开发，涉及信贷流程支撑、用信管理、动态定价校验、权限控制和历史审计数据维护。

Some of the engineering patterns I have practiced:

我实际接触并使用过的一些工程实践：

- Redis + MySQL storage for current-state cache and historical traceability.
- 使用 Redis + MySQL 兼顾当前状态查询和历史数据追溯。
- Redis `SETNX` idempotency for duplicate-submit prevention.
- 使用 Redis `SETNX` 做重复提交防护。
- Custom annotations and AOP for business-rule validation.
- 使用自定义注解和 AOP 承载业务规则校验。
- Scheduled synchronization and schema evolution with Flyway.
- 使用定时任务做数据同步，并通过 Flyway 管理表结构演进。
- MyBatis dynamic SQL and rule-based business classification.
- 使用 MyBatis 动态 SQL 和规则匹配处理业务字段分类。

## Tech Stack / 技术栈

```text
Java / Spring Boot / Spring Cloud / MyBatis / MySQL / Redis
Nacos / OpenFeign / Gateway / Spring Security / AOP / Flyway
Swagger / Vue2 / Axios / CEMS Workflow / SQL Troubleshooting
```

```text
Java 后端 / 微服务 / 金融业务系统 / 工作流集成
接口联调 / 动态 SQL / 数据一致性 / 幂等控制 / 问题排查
```

## Engineering Style / 工程风格

I prefer building software with clear business boundaries, traceable data behavior, and low-risk changes. I care about whether a module can survive real workflow branches, rollback scenarios, empty-value updates, repeated submissions, and cross-team integration.

我更偏向稳健、可追踪、低风险的开发方式。相比只关注代码是否写完，我更在意模块在真实业务分支、流程回退、空值更新、重复提交和跨团队联调中是否可靠。

My current direction is to grow into a Java backend engineer who understands both business complexity and system reliability, especially in finance, credit, and enterprise workflow systems.

我目前的成长方向是：成为既理解复杂业务，又能处理系统可靠性问题的 Java 后端工程师，尤其关注金融、信贷和企业工作流系统。

## Selected Project Notes / 项目速览

- **Credit collateral management system**: collateral workflow modules, approval-state handling, field echo, dynamic SQL troubleshooting, and front-backend integration.
- **铁岭银行综合信贷系统**：押品流程模块、审批状态处理、字段回显、动态 SQL 排查和前后端联调。
- **Corporate online-loan platform**: interest-rate pricing validation, permission control, idempotency, audit data storage, and business-field rule matching.
- **北京银行统 e 融 2.0**：利率定价校验、权限控制、幂等处理、审计数据存储和业务字段规则匹配。
- **XiYuNote**: a university graduation project for note management, covering JWT authentication, note CRUD, category management, MyBatis persistence, pagination, and Markdown rendering.
- **XiYuNote**：大学毕业项目，个人笔记管理系统，包含 JWT 鉴权、笔记增删改查、分类管理、MyBatis 持久化、分页查询和 Markdown 渲染。

## Currently Interested In / 当前关注

- Java backend engineering / Java 后端工程
- Financial technology and credit systems / 金融科技与信贷系统
- Enterprise workflow systems / 企业级工作流系统
- Data consistency and reliability / 数据一致性与系统可靠性
- Backend troubleshooting and maintainable module design / 后端排障与可维护模块设计
