# ADR-003: Use PostgreSQL for Relational Persistence

- **Status:** Proposed
- **Date:** 2026-12-15

## Context

The project needs a relational database to practise persistence and service data ownership.

## Decision

Use PostgreSQL for service-owned relational data. Each service owns its schema, migrations, and data access. A shared local PostgreSQL server may host separate databases during development, but services must not access each other's data.

## Alternatives considered

- **SQL Server:** viable relational database, but PostgreSQL is the selected project database.
- **One shared application database:** simpler initially, but obscures service ownership and encourages coupling.

## Consequences

Positive:
- Provides transactional relational persistence.
- Supports practical EF Core and migration workflows.
- Reinforces database-per-service ownership.

Trade-offs:
- Multiple service databases require setup and migration coordination.
- Cross-service queries require APIs, events, or local read models rather than database joins.
