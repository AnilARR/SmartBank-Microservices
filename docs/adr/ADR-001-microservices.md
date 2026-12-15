# ADR-001: Use Independently Deployable Services

- **Status:** Proposed
- **Date:** 2026-12-15

## Context

The main learning objective is to refresh practical microservices architecture in .NET. A single deployable application would not demonstrate independent service execution, communication boundaries, or partial failure.

## Decision

Build the illustrative SmartBank system from multiple independently runnable and deployable ASP.NET Core services. Begin with two small services to demonstrate the fundamentals before expanding the topology.

## Alternatives considered

- **Monolith only:** simpler to run, but does not meet the project's microservices learning objective.
- **Large enterprise service set from day one:** introduces too much complexity before communication and deployment fundamentals are practised.

## Consequences

Positive:
- Demonstrates independent runtime and deployment boundaries.
- Allows direct comparison of synchronous and asynchronous communication.
- Makes service failures and network boundaries visible.

Trade-offs:
- Requires local orchestration and more operational setup.
- Introduces network, configuration, contract, and consistency concerns.
- Requires discipline to avoid creating services that are too small or tightly coupled.
