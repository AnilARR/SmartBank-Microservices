# SmartBank Project Overview

- **Status:** Draft
- **Product:** End-to-end mini-banking application
- **Architecture:** Independently deployable .NET microservices
- **Development method:** Specification-Driven Development (SDD)

## 1. Purpose

SmartBank is a realistic, functional mini-banking application. It will implement connected customer and banking workflows rather than isolated sample endpoints. The application will use .NET microservices, PostgreSQL, and Apache Kafka, with production-oriented engineering practices.

The project also provides a practical environment to strengthen microservices architecture skills. Learning is achieved by designing and building a coherent application, not by replacing the product goal with standalone technology exercises.

## 2. Product vision

Provide a secure digital-banking experience in which a customer can be onboarded, hold one or more accounts, view balances and transaction history, and initiate transfers. The system must preserve financial correctness, record auditable ledger movements, and communicate important business events to dependent services.

The detailed product scope, customer journeys, limits, account types, and business rules will be specified and reviewed before implementation.

## 3. Product capabilities

The planned capability areas include:

1. Customer onboarding and profile management.
2. Identity, authentication, and authorization.
3. Account opening, status, and inquiry.
4. Balance and available-funds management.
5. Money transfer initiation and lifecycle management.
6. Ledger and balanced financial postings.
7. Transaction history and account statements (scope to be specified).
8. Customer notifications and delivery tracking.
9. Audit trail and operational support capabilities.

These are candidate capability areas, not a final service decomposition. Service boundaries will be based on business ownership, consistency requirements, and independent deployability.

## 4. Engineering objectives

The application must demonstrate:

- Independently runnable and deployable ASP.NET Core services.
- Explicit service ownership and API/event contracts.
- Synchronous HTTP communication where an immediate response is needed.
- Asynchronous event-driven communication using Apache Kafka.
- Service-owned PostgreSQL persistence and migrations.
- API Gateway routing using YARP.
- Reliable money movement with ledger invariants, idempotency, and auditability.
- Resilience, security, observability, automated testing, containers, and CI/CD.

## 5. Scope and delivery approach

Build the application incrementally, with each increment delivering a coherent and testable capability. Start with the platform foundation and a small number of services, then add business workflows without prematurely creating a large set of services.

Each feature must have a reviewed specification, acceptance criteria, design, implementation plan, and validation evidence before it is considered complete.

## 6. Non-goals and boundaries

- No connection to real banking rails, payment networks, or external financial institutions in the initial scope.
- No real customer personal data or real funds.
- No claim of regulatory certification or production authorization.
- No premature adoption of Kubernetes or other infrastructure without a justified requirement.
- No service-per-table or service-per-CRUD-endpoint decomposition.

The initial environment is local and uses synthetic data. Production-oriented design practices do not by themselves make the application certified or suitable for handling real funds.

## 7. Technology direction

| Concern | Planned technology |
|---|---|
| Runtime and language | .NET 10 and C# |
| HTTP services | ASP.NET Core Web API |
| Gateway | YARP |
| Event streaming | Apache Kafka |
| Database | PostgreSQL |
| Data access | Entity Framework Core where appropriate |
| Local infrastructure | Docker and Docker Compose |
| Source control | GitHub |
| CI | GitHub Actions |

Exact package versions, hosting topology, and infrastructure configuration will be defined in the relevant specifications and ADRs.

## 8. Quality attributes

The design must address correctness, security, privacy, auditability, availability, reliability, performance, maintainability, observability, and recoverability. Quantitative targets will be defined in the non-functional requirements after workload and usage assumptions are agreed.

## 9. Success criteria

SmartBank is successful when the specified customer journeys work end to end; service boundaries and communication are independently testable; financial invariants hold under retries and failures; and the system can be built, tested, run, observed, and deployed through documented processes.

## 10. Data handling

Use synthetic data for development and testing. Never commit credentials, secrets, access tokens, or personal customer information.
