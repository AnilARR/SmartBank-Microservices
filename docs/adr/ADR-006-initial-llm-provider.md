# ADR-006: Initial LLM Provider for SmartBank AI Assistant

- **Status:** Proposed
- **Date:** 2026-12-15
- **Decision owners:** SmartBank project

## Context

The AI Assistant requires chat completion and embedding generation for the first release. SmartBank is implemented in C#/.NET 10 and uses Microsoft.Extensions.AI to avoid coupling application logic to one model provider.

The first development iteration uses synthetic customer and account data. A production deployment may later process sensitive financial context and therefore requires a separate provider and data-handling review.

## Decision

1. Use the **OpenAI API as the initial development provider**, accessed through the Microsoft.Extensions.AI OpenAI adapter.
2. Use synthetic SmartBank data during local development and evaluation.
3. Keep chat and embedding model identifiers, endpoints, and credentials in configuration and dependency injection. Do not hardcode model IDs in business logic.
4. Keep **Azure OpenAI as the preferred production candidate for evaluation**, not as an automatically approved production decision.
5. Before any production provider receives customer-specific data, complete security, privacy, data residency, retention, contractual, availability, and cost reviews.
6. Keep the provider boundary replaceable so another provider supported by Microsoft.Extensions.AI / Agent Framework can be adopted without changing domain-service contracts.

## Rationale

- The OpenAI .NET integration can be adapted to the IChatClient abstraction through Microsoft.Extensions.AI.
- The same abstraction supports provider changes with minimal application-code changes.
- OpenAI API provides a straightforward development path using synthetic data.
- Azure OpenAI is a candidate for a later Azure-hosted environment with enterprise identity and governance requirements, subject to review.

## Model and embedding configuration

- Chat and embedding models are configured independently.
- Embedding dimensions must match the pgvector column definition and index configuration.
- Changing the embedding model or dimensions requires a versioned re-embedding and index migration plan.
- Model selection is based on evaluation of answer quality, tool-use reliability, latency, cost, context limits, and supported capabilities. No model ID is frozen by this ADR.

## Consequences

### Benefits
- Development can begin without coupling the service to a single vendor SDK throughout the codebase.
- Provider configuration can be changed independently of banking service contracts.
- Synthetic data can be used to validate the assistant before any sensitive data is considered.

### Trade-offs
- The team must test provider-specific behavior, rate limits, structured output, tool calling, and embedding compatibility.
- Production use remains blocked until the provider/data-handling review is completed.
- Re-embedding is required when changing embedding model dimensions or incompatible vector representations.

## Alternatives considered

1. **Azure OpenAI from day one:** viable, but requires an Azure resource/deployment and environment configuration. Keep as production candidate; local development may use direct OpenAI API with synthetic data.
2. **Anthropic or another hosted provider as initial default:** viable through provider integrations, but not selected as the initial implementation default.
3. **Local model through Ollama:** useful for offline experiments, but model quality, operational footprint, and embedding compatibility need separate evaluation before adoption.

## References

- [Microsoft.Extensions.AI overview](https://learn.microsoft.com/en-us/dotnet/core/extensions/artificial-intelligence)
- [Microsoft.Extensions.AI OpenAI adapter](https://www.nuget.org/packages/Microsoft.Extensions.AI.OpenAI)
- [.NET OpenAI/Azure OpenAI quickstart](https://learn.microsoft.com/en-us/dotnet/ai/quickstarts/prompt-model)
- [pgvector EF Core integration](https://www.npgsql.org/efcore/mapping/vector-search.html)
