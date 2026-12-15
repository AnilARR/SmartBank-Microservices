# SmartBank Microservices

SmartBank is a **realistic, end-to-end mini-banking application** built with independently deployable .NET microservices. It is not a throwaway CRUD demo: it will implement meaningful banking workflows, enforce business rules, persist data, communicate across service boundaries, and include production-oriented reliability, security, testing, and operations practices.

The system is developed using **Specification-Driven Development (SDD)**. Requirements and specifications guide architecture, implementation, and validation. Coding starts only after the relevant specifications and design are reviewed.

## Product direction

SmartBank will model core digital-banking capabilities such as customer onboarding, account management, balances, fund transfers, ledger postings, transaction history, authentication, notifications, and an AI Banking Assistant. The assistant will answer product questions, summarize authorized account activity, and later support carefully controlled agent workflows. The exact scope and rules will be specified before implementation.

The application should behave like a coherent banking system, not a collection of disconnected sample APIs. Financial workflows must have explicit invariants, auditability, idempotency, and failure recovery.

## Architecture and technology

| Area | Choice |
|---|---|
| Architecture | Independently deployable microservices |
| Language and runtime | C# / .NET 10 |
| Service APIs | ASP.NET Core Web API |
| Messaging | Apache Kafka |
| Relational database | PostgreSQL |
| Data access | Entity Framework Core where appropriate |
| API Gateway | YARP |
| Containers | Docker and Docker Compose |
| Source control | GitHub |
| AI service | C# / .NET 10 / ASP.NET Core Web API |
| Model integration | Microsoft.Extensions.AI |
| Agent orchestration (later phase) | Microsoft Agent Framework for .NET |
| AI retrieval | RAG with PostgreSQL / pgvector |
| Selected AI provider | OpenAI API via Microsoft.Extensions.AI |
| AI tool interoperability | Model Context Protocol (MCP), official C# SDK |

| CI/CD | GitHub Actions |

Services will own their data and communicate through documented APIs and integration events. The AI Assistant is a separately deployable .NET API/microservice that uses the OpenAI API through Microsoft.Extensions.AI and an MCP client to discover and invoke allowlisted tools from the internal SmartBank MCP Server. The MCP Server is a .NET 10 adapter over authenticated SmartBank APIs; it does not access banking databases directly. It has no direct access to banking databases and cannot independently post financial transactions. No Python runtime is required. Build and validate core banking APIs first; integrate the AI Assistant with those APIs afterward. Keep the OpenAI API key server-side in secure configuration. HTTP will be used where an immediate response is required; Kafka will support asynchronous event-driven workflows. Kafka is the selected messaging technology; RabbitMQ is not in scope.

## Engineering principles

- Model real business capabilities and enforce business invariants.
- Keep services independently deployable and data ownership explicit.
- Design money movement around a reliable ledger and balanced postings.
- Protect financial operations with idempotency and auditable state transitions.
- Handle distributed failures, retries, duplicate events, and eventual consistency deliberately.
- Apply authentication, authorization, secure configuration, observability, automated testing, and CI/CD.
- Record material architecture decisions in ADRs.

## Specification-Driven Development

1. Define product and business requirements.
2. Write detailed feature and architecture specifications.
3. Define acceptance criteria, including failure and security scenarios.
4. Review and agree on the design.
5. Implement the approved increment.
6. Run automated tests and validate acceptance criteria.
7. Update documentation when decisions or behavior change.

See [AI Assistant First Release Specification](specifications/service-specifications/ai-assistant-first-release.md), [ADR-006](docs/adr/ADR-006-initial-llm-provider.md), and [ADR-007](docs/adr/ADR-007-mcp-integration.md) for AI use cases, OpenAI provider selection, and MCP integration. See [AGENTS.md](AGENTS.md) for repository-wide engineering rules and [docs/](docs/README.md) for the documentation index. The [AI Assistant architecture](docs/05-ai-assistant-architecture.md) defines the RAG, agent, privacy, and action-confirmation approach.

## Current status

**Requirements and architecture definition.** No application implementation has been added yet. This is intentional: the first implementation increment will begin after its specifications and design are reviewed.

## Repository structure

```text
.
├── AGENTS.md
├── README.md
├── docs/
├── specifications/
├── plans/
├── skills/
├── src/
├── tests/
└── infrastructure/
```

## Environment and production boundary

The initial implementation and verification environment will be local. The architecture and code should follow production-oriented engineering practices, but this repository is not by itself a regulated or certified banking platform. It will not connect to real banking rails or process real customer funds unless a separate, formally approved production scope, compliance review, security assessment, and operational readiness process is established.

Use synthetic customer and account data during development. Never commit credentials, secrets, access tokens, or personal customer information.
