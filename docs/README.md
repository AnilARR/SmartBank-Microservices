# Documentation Index

This folder contains the SmartBank product overview, system requirements, architecture design, and Architecture Decision Records.

## Core documents

| Document | Purpose | Status |
|---|---|---|
| [Project overview](01-project-overview.md) | Product purpose, banking capabilities, scope, and constraints | Draft |
| [System requirements](02-learning-requirements.md) | Functional, financial-correctness, and quality requirements | Draft |
| [Initial architecture](03-initial-architecture.md) | High-level microservices topology and architecture principles | Draft |
| [Detailed microservices architecture](04-microservices-architecture.md) | Service boundaries, ownership, HTTP/Kafka communication, transfer workflow, reliability, and acceptance criteria | Draft for review |
| [AI Assistant and Agent Architecture](05-ai-assistant-architecture.md) | .NET AI service, OpenAI integration, RAG, MCP client/server, controlled tools, and later agent workflows | Draft for review |
| [AI Assistant First Release Specification](../specifications/service-specifications/ai-assistant-first-release.md) | First six customer-facing use cases, provider defaults, read-only tools, security, and acceptance criteria | Draft for review |

## Architecture Decision Records

See [adr/README.md](adr/README.md).

## Document lifecycle

Documents begin as **Draft**. A design is ready for implementation only after its business rules and open questions have been resolved, acceptance criteria are testable, and the user has reviewed the specification.
