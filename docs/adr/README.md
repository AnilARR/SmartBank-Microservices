# Architecture Decision Records

ADRs capture material technical decisions and their trade-offs. They are immutable historical records: when a decision changes, add a new ADR that supersedes the old one rather than silently rewriting history.

## Status definitions

- **Proposed:** under discussion; not yet accepted.
- **Accepted:** selected for the project.
- **Superseded:** replaced by a later ADR.
- **Deprecated:** no longer relevant to the project.

## Index

| ADR | Decision | Status |
|---|---|---|
| [ADR-001](ADR-001-microservices.md) | Use independently deployable services for the learning project | Proposed |
| [ADR-002](ADR-002-apache-kafka.md) | Use Apache Kafka for asynchronous event streaming | Proposed |
| [ADR-003](ADR-003-postgresql.md) | Use PostgreSQL for relational persistence | Proposed |
| [ADR-004](ADR-004-sdd.md) | Use Specification-Driven Development | Proposed |
| [ADR-005](ADR-005-dotnet-ai-stack.md) | Implement the AI Assistant using .NET-native AI libraries and frameworks | Accepted |
| [ADR-006](ADR-006-initial-llm-provider.md) | Use the OpenAI API as the selected LLM provider | Accepted |
| [ADR-007](ADR-007-mcp-integration.md) | Add an internal .NET MCP server and AI Assistant MCP client | Accepted |
