# Repository Instructions

These instructions apply to all work in this repository. Tool-specific agent files may refer to this document, but must not weaken its requirements.

## Project intent

SmartBank is a hands-on project for refreshing production-oriented .NET microservices engineering. The banking domain is an illustrative scenario. The primary learning objective is understanding service architecture, independent execution and deployment, communication patterns, reliability, and operational practices.

This is a learning system, not a real banking or payment product.

## Specification-Driven Development

Follow this workflow for every meaningful feature:

1. **Discover**: identify the user problem, scope, constraints, and existing project conventions.
2. **Specify**: write or update the feature specification before implementation.
3. **Define acceptance criteria**: make expected behavior observable and testable.
4. **Design**: document affected services, contracts, data ownership, communication, failure behavior, and security considerations.
5. **Plan**: break the approved specification into small implementation tasks.
6. **Implement**: make only changes required by the approved specification.
7. **Validate**: run relevant unit, integration, contract, and/or end-to-end tests and report results.
8. **Document**: update specifications, architecture diagrams, ADRs, and setup documentation when behavior or decisions change.

Do not begin implementation when the required specification is missing, materially ambiguous, or not yet reviewed. Ask for clarification only when a material decision cannot be safely resolved from existing requirements.

## Specification requirements

A feature specification should include, where applicable:

- Purpose and context
- Goals and explicit non-goals
- Actors and triggering conditions
- Functional behavior
- API or event contracts
- Data ownership and persistence rules
- Validation and error behavior
- Security and privacy considerations
- Reliability and failure scenarios
- Observability requirements
- Acceptance criteria
- Test scenarios and dependencies

Use stable identifiers for requirements and acceptance criteria (for example, `REQ-001` and `AC-001`).

## Architecture principles

- A service owns its business capabilities and persisted data.
- A service must not read or write another service's database directly.
- Prefer clear, explicit contracts over shared implementation coupling.
- Use synchronous HTTP only when an immediate response or query is required.
- Use Apache Kafka for asynchronous events and eventual-consistency workflows where appropriate.
- Do not introduce distributed transactions casually; document consistency and recovery behavior.
- Make event consumers safe against duplicate delivery.
- Design for timeouts, retries, backoff, cancellation, and partial failure.
- Keep services independently runnable and deployable.
- Prefer the simplest design that demonstrates the intended microservices concept.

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

Do not upgrade, replace, or add major technologies without updating or creating an ADR and obtaining review.

## Coding standards (when implementation is approved)

- Use clear, descriptive names and small cohesive components.
- Use asynchronous APIs for I/O-bound work and propagate cancellation tokens.
- Validate external input at service boundaries.
- Keep secrets out of source control; use environment configuration or an approved secret store.
- Use structured logging; never log credentials, tokens, or sensitive customer data.
- Handle errors explicitly; do not swallow exceptions.
- Keep configuration environment-specific and avoid hard-coded endpoints.
- Add automated tests for business behavior and important failure cases.
- Avoid premature abstractions and unnecessary shared libraries.

## Testing and validation

- Every behavior change needs relevant automated tests.
- Unit tests cover domain and application behavior without infrastructure.
- Integration tests verify persistence, HTTP boundaries, Kafka behavior, and service wiring where applicable.
- Contract tests should protect API and event compatibility as the project grows.
- State exactly which commands were run and whether they passed.
- Do not claim a test passed unless it was executed and its result observed.

## Documentation and ADRs

- Keep the documentation index current.
- Record material architecture choices as numbered ADRs with context, decision, alternatives, consequences, and status.
- Update diagrams when service dependencies or communication paths change.
- Mark assumptions and unresolved decisions explicitly.

## Git workflow

- Use focused commits with clear messages.
- Do not commit generated build output, local secrets, credentials, or machine-specific files.
- Keep pull requests focused and describe specification, implementation, testing, and known limitations.
- Do not modify unrelated files.

## Current phase

The repository is in the documentation and architecture phase. Do not create application source code, project files, Dockerfiles, or deployment workflows until the relevant specifications and implementation plan have been reviewed.
