# ADR-001: Use Independently Deployable Microservices

- **Status:** Proposed
- **Date:** 2026-12-15

## Context

SmartBank is intended to be a coherent mini-banking application with customer, account, money movement, ledger, transaction, identity, and notification capabilities. A single deployable application would not meet the requirement for independently owned and deployable services. At the same time, splitting every table or CRUD operation into a service would create unnecessary distributed complexity.

## Decision

Build SmartBank using independently runnable and deployable ASP.NET Core services. Define service boundaries around cohesive business capabilities, data ownership, consistency needs, and operational autonomy. Begin implementation with a small service slice, then evolve the architecture as business workflows are specified.

## Alternatives considered

- **Modular monolith:** a valid architecture for many products, but it would not meet this project's explicit microservices architecture requirement.
- **Service per table or endpoint:** rejected because it creates excessive network calls and tight distributed coupling.
- **Large fixed service topology from day one:** rejected because boundaries should be validated against business workflows and consistency requirements.

## Consequences

Positive:
- Services can be developed, tested, deployed, and scaled independently.
- Business capabilities have explicit ownership.
- Synchronous APIs and asynchronous events can be selected according to workflow needs.
- Partial failures and distributed consistency are addressed as first-class design concerns.

Trade-offs:
- Requires operational automation, observability, contract governance, and local orchestration.
- Introduces network, security, configuration, and data consistency concerns.
- Financial workflows need explicit ledger, idempotency, audit, and recovery design.
- Boundaries must be reviewed as requirements become clearer.
