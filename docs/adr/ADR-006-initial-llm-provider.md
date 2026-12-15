# ADR-006: Initial LLM Provider for SmartBank AI Assistant

- **Status:** Accepted
- **Date:** 2026-12-15
- **Decision owners:** SmartBank project

## Context

The AI Assistant requires chat completion and embedding generation for the first release. SmartBank is implemented in C#/.NET 10 and uses Microsoft.Extensions.AI to avoid coupling application logic to one model provider.

The first development iteration uses synthetic customer and account data. A production deployment may later process sensitive financial context and therefore requires a separate provider and data-handling review.

## Decision

1. Use the **OpenAI API** as SmartBank's selected LLM provider for development and the initial application integration, accessed through the Microsoft.Extensions.AI OpenAI adapter.
2. Use synthetic SmartBank data during local development and evaluation.
3. Keep chat and embedding model identifiers, endpoints, and credentials in configuration and dependency injection. Do not hardcode model IDs in business logic.
4. Use the user's existing OpenAI API key through local user-secrets/environment configuration; never commit it or expose it to the browser/client.
5. Before connecting real customer-specific data in any hosted environment, complete security, privacy, data handling, retention, contractual, availability, and cost reviews for the OpenAI API usage.
6. Keep a provider abstraction so a different provider can be considered later through a separately reviewed ADR. OpenAI remains the selected provider; Azure OpenAI is not part of the current implementation decision.

## Rationale

- The OpenAI .NET integration can be adapted to the IChatClient abstraction through Microsoft.Extensions.AI.
- The same abstraction supports provider changes with minimal application-code changes.
- OpenAI API provides a straightforward development path using synthetic data.
- The OpenAI API is the selected provider for the initial implementation because the project already has an API key available.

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
- Any use with real customer financial data remains blocked until the provider/data-handling review is completed.
- Re-embedding is required when changing embedding model dimensions or incompatible vector representations.

## Alternatives considered

1. **Azure OpenAI:** not selected for the current implementation; it may be reconsidered through a future ADR if requirements change.
2. **Anthropic or another hosted provider as initial default:** viable through provider integrations, but not selected as the initial implementation default.
3. **Local model through Ollama:** useful for offline experiments, but model quality, operational footprint, and embedding compatibility need separate evaluation before adoption.

## References

- [Microsoft.Extensions.AI overview](https://learn.microsoft.com/en-us/dotnet/core/extensions/artificial-intelligence)
- [Microsoft.Extensions.AI OpenAI adapter](https://www.nuget.org/packages/Microsoft.Extensions.AI.OpenAI)
- [.NET OpenAI/Azure OpenAI quickstart](https://learn.microsoft.com/en-us/dotnet/ai/quickstarts/prompt-model)
- [pgvector EF Core integration](https://www.npgsql.org/efcore/mapping/vector-search.html)
