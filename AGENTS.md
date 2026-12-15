# Repository Instructions

These instructions apply to all work in this repository. Tool-specific agent files may refer to this document, but must not weaken its requirements.

## Project intent

SmartBank is a realistic, end-to-end mini-banking application built with independently deployable .NET microservices. It is not a throwaway demo or a set of disconnected sample APIs. It must implement coherent banking workflows, meaningful business rules, persistent data, service-to-service communication, and production-oriented engineering practices.

The application is initially developed and verified in a local environment. Do not represent it as a regulated, certified, or live banking platform, and do not connect it to real banking rails or process real funds without a separately approved production and compliance scope. Use synthetic data.

## Specification-Driven Development

Follow this workflow for every meaningful feature:

1. **Discover**: identify the business problem, actors, scope, constraints, and existing project conventions.
2. **Specify**: write or update the business and feature specification before implementation.
3. **Define acceptance criteria**: make expected business behavior observable and testable, including edge cases and failure scenarios.
4. **Design**: document affected services, contracts, data ownership, communication, consistency, failure recovery, and security.
5. **Plan**: break the approved specification into small implementation tasks.
6. **Implement**: make only changes required by the approved specification.
7. **Validate**: run relevant unit, integration, contract, and end-to-end tests and report results.
8. **Document**: update specifications, architecture diagrams, ADRs, and operational documentation when behavior or decisions change.

Do not begin implementation when the required specification is missing, materially ambiguous, or not yet reviewed. Ask for clarification only when a material business or technical decision cannot be safely resolved from existing requirements.

## Specification requirements

A feature specification should include, where applicable:

- Business purpose and context
- Goals and explicit non-goals
- Actors and triggering conditions
- Business rules and invariants
- Functional behavior and state transitions
- API or event contracts
- Data ownership and persistence rules
- Validation and error behavior
- Security, privacy, and audit requirements
- Reliability and failure/recovery scenarios
- Observability requirements
- Acceptance criteria
- Automated test scenarios and dependencies

Use stable identifiers for requirements and acceptance criteria (for example, `REQ-001` and `AC-001`).

## Architecture principles

- A service owns a cohesive business capability and its persisted data.
- A service must not read or write another service's database directly.
- Define boundaries around business capabilities and consistency needs, not simply around tables or CRUD endpoints.
- Prefer clear, explicit contracts over shared implementation coupling.
- Use synchronous HTTP when an immediate response or query is required.
- Use Apache Kafka for appropriate asynchronous events and eventual-consistency workflows.
- Treat financial state changes as controlled business operations with auditable state transitions.
- Use a ledger model for money movement; posted debit and credit entries must balance.
- Protect commands that may be retried with idempotency.
- Do not introduce distributed transactions casually; document consistency, compensation, and recovery behavior.
- Make event consumers safe against duplicate delivery.
- Design for timeouts, retries, backoff, cancellation, and partial failure.
- Keep services independently runnable and deployable.
- Prefer the simplest design that satisfies the business requirements without sacrificing correctness.

## Technology direction

The initial project direction is:

- C# and .NET 10
- ASP.NET Core Web API
- Apache Kafka (not RabbitMQ)
- PostgreSQL
- Entity Framework Core where appropriate
- YARP as the planned API Gateway
- Docker and Docker Compose
- GitHub Actions for CI/CD
- C# / .NET 10 ASP.NET Core for every application service, including AI Assistant
- Microsoft.Extensions.AI for provider-neutral LLM and embedding integration
- Microsoft Agent Framework for .NET for multi-step agent workflows when needed
- PostgreSQL with pgvector for approved RAG knowledge retrieval

Do not introduce a Python application/runtime for AI; SmartBank AI services are implemented in .NET. Do not upgrade, replace, or add major technologies without updating or creating an ADR and obtaining review.

## Coding standards (when implementation is approved)

- Use clear, descriptive names and small cohesive components.
- Use asynchronous APIs for I/O-bound work and propagate cancellation tokens.
- Validate external input at service boundaries.
- Keep secrets out of source control; use environment configuration or an approved secret store.
- Use structured logging; never log credentials, tokens, or sensitive customer data.
- Handle errors explicitly; do not swallow exceptions.
- Keep configuration environment-specific and avoid hard-coded endpoints.
- Add automated tests for business behavior, invariants, concurrency, and important failure cases.
- Avoid premature abstractions and unnecessary shared libraries.

## Testing and validation

- Every behavior change needs relevant automated tests.
- Unit tests cover domain and application behavior without infrastructure.
- Integration tests verify persistence, HTTP boundaries, Kafka behavior, and service wiring where applicable.
- Contract tests should protect API and event compatibility.
- End-to-end tests should cover critical customer journeys and money movement workflows.
- State exactly which commands were run and whether they passed.
- Do not claim a test passed unless it was executed and its result observed.

## Documentation and ADRs

- Keep the documentation index current.
- Record material architecture choices as numbered ADRs with context, decision, alternatives, and consequences.
- Update diagrams when service dependencies or communication paths change.
- Mark assumptions and unresolved business rules explicitly.

## Git workflow

- Use focused commits with clear messages.
- Do not commit generated build output, local secrets, credentials, or machine-specific files.
- Keep pull requests focused and describe specification, implementation, testing, and known limitations.
- Do not modify unrelated files.

## Current phase

The product requirements and architecture foundation remains subject to the review statuses of its documents. Increment 1 — Service Platform Foundation has been explicitly approved by the user on 2026-12-15; its approved scope and acceptance criteria are recorded in `plans/increment-1-service-platform-foundation.md`. Implementation is authorized only within that increment's approved boundaries. YARP remains deferred to Increment 2, Apache Kafka to Increment 3, and PostgreSQL/EF Core to Increment 4. Other features and increments remain documentation/planning-only until separately reviewed and approved.
