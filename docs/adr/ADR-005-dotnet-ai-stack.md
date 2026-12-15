# ADR-005: Implement the AI Assistant in .NET

- **Status:** Accepted
- **Date:** 2026-12-15
- **Decision owners:** SmartBank project

## Context

SmartBank includes an AI Banking Assistant with retrieval-augmented generation (RAG), provider-independent LLM integration, and controlled agent workflows. The core banking platform is built with C# and .NET 10.

The AI capability must integrate with the same engineering standards, authentication model, observability, deployment practices, and service-to-service contracts as the rest of SmartBank. A separate Python runtime would introduce another application stack and operational boundary.

## Decision

Implement the AI Assistant as an independently deployable C# / .NET 10 ASP.NET Core Web API service.

Use the following .NET-oriented technology direction:

- **Microsoft.Extensions.AI** for provider-neutral chat and embedding abstractions.
- **Microsoft Agent Framework for .NET** for multi-step agent orchestration and controlled tool workflows when needed.
- **PostgreSQL with pgvector** for approved knowledge embeddings and retrieval.
- Evaluate **Microsoft.Extensions.DataIngestion** and **Microsoft.Extensions.VectorData** for ingestion and vector-store abstractions, validating .NET 10 compatibility and the selected pgvector connector before implementation.
- Use typed, authenticated HTTP clients to call SmartBank domain services.

The LLM provider remains configurable behind an adapter boundary. Provider selection, model capabilities, embedding dimensions, data residency, retention, and cost must be reviewed before deployment.

No Python application or runtime is required for SmartBank AI.

## Security and domain boundaries

- The AI service does not own customer, account, transfer, balance, or ledger records.
- The AI service has no direct database access to banking service stores.
- Tool calls are allowlisted, authenticated, authorized, schema-validated, and audited.
- The model cannot access unrestricted SQL or receive database credentials.
- AI cannot call Ledger posting APIs directly.
- Any future transfer action requires a separate authenticated confirmation bound to the exact transfer details and is submitted through Transfer Service.
- Customer-specific financial data is fetched through authorized domain APIs; it is not embedded into a shared general-purpose RAG knowledge index.

## Consequences

### Benefits
- One application runtime and common engineering practices across SmartBank.
- Provider-independent model integration through .NET abstractions.
- Native integration with ASP.NET Core dependency injection, authentication, configuration, logging, and telemetry.
- Clear separation between AI orchestration and authoritative banking business rules.

### Trade-offs
- The team must validate .NET package maturity, provider connectors, and pgvector integration for the chosen .NET 10 baseline.
- Some AI ecosystem examples or integrations may be more readily available in other languages; only add an additional runtime if a future reviewed requirement justifies it.
- Agent orchestration adds complexity and should be introduced only when deterministic application code and simple tool calling are insufficient.

## Alternatives considered

1. **Python/FastAPI AI microservice:** rejected to keep the application stack consistently .NET.
2. **Direct provider SDK calls throughout the service:** rejected because it creates provider coupling; use Microsoft.Extensions.AI abstractions and an adapter boundary.
3. **Agent framework for every chat request:** rejected; simple chat and retrieval should remain straightforward application workflows. Use Microsoft Agent Framework only for genuinely multi-step agent behavior.

## References

- [Microsoft .NET AI ecosystem](https://learn.microsoft.com/en-us/dotnet/ai/dotnet-ai-ecosystem)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/agent-framework/overview)
- [Microsoft Agent Framework 1.0 announcement](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0/)
