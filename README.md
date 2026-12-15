# SmartBank Microservices

A production-oriented learning project for refreshing and practising **.NET microservices architecture** through a small banking example.

The project is developed using **Specification-Driven Development (SDD)**: requirements and specifications guide architecture, implementation, and validation. Coding starts only after the relevant specifications and design are reviewed.

## Learning goals

- Create and run independently deployable ASP.NET Core services.
- Understand service boundaries, API composition, and inter-service communication.
- Implement synchronous HTTP communication and asynchronous event-driven communication.
- Use **Apache Kafka** for event streaming and service integration.
- Persist service-owned data using **PostgreSQL**.
- Explore API Gateway, resilience, security, observability, containers, and CI/CD.
- Practise production-minded design decisions and document trade-offs.

## Initial technology direction

| Area | Choice |
|---|---|
| Language and runtime | C# / .NET 10 |
| Service APIs | ASP.NET Core Web API |
| Messaging | Apache Kafka |
| Relational database | PostgreSQL |
| Data access | Entity Framework Core where appropriate |
| API Gateway | YARP |
| Containers | Docker and Docker Compose |
| Source control | GitHub |
| CI/CD | GitHub Actions |

Technology choices are subject to documented Architecture Decision Records (ADRs). Versions and deployment details will be confirmed in the relevant specifications before implementation.

## How we work

1. Define the learning scope and requirements.
2. Write feature and architecture specifications.
3. Define acceptance criteria and validation approach.
4. Review and agree on the design.
5. Implement the smallest useful increment.
6. Run automated tests and validate acceptance criteria.
7. Update documentation when decisions or behavior change.

See [AGENTS.md](AGENTS.md) for repository-wide development rules and [docs/](docs/README.md) for the documentation index.

## Current status

**Documentation and design phase.** No application code has been added yet.

## Repository structure

```text
.
├── AGENTS.md
├── README.md
├── docs/
│   ├── README.md
│   ├── 01-project-overview.md
│   ├── 02-learning-requirements.md
│   ├── 03-initial-architecture.md
│   └── adr/
├── specifications/
│   ├── README.md
│   ├── service-specifications/
│   ├── api-specifications/
│   └── acceptance-criteria/
├── plans/
│   └── implementation-roadmap.md
├── src/
├── tests/
└── infrastructure/
```

## Scope note

SmartBank is a learning and demonstration system. It is not a real banking platform and must not be used to process real funds, store real customer data, or provide regulated financial services.
