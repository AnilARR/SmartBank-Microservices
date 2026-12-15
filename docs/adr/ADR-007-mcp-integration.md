# ADR-007: Add Model Context Protocol (MCP) to SmartBank AI integration

- **Status:** Accepted
- **Date:** 2026-12-15
- **Decision owners:** SmartBank project

## Context

SmartBank has independently deployable .NET banking microservices and a separately deployable .NET AI Assistant that uses the OpenAI API through Microsoft.Extensions.AI. The assistant needs a secure, reusable way to discover and invoke approved capabilities exposed by SmartBank services.

Directly wiring every domain operation as a private AI-specific function would work initially, but it would tightly couple the assistant to individual tool implementations and make future integrations less standardized. MCP provides a protocol for exposing tools, resources, and prompts to AI clients.

## Decision

1. Add a dedicated **SmartBank MCP Server**, implemented in C#/.NET 10 using the official MCP C# SDK.
2. Host the MCP server with ASP.NET Core and use authenticated Streamable HTTP for internal service-to-service communication.
3. Implement an MCP client inside the AI Assistant Service. The assistant discovers approved MCP tools and supplies only application-allowlisted tools to Microsoft.Extensions.AI.
4. Treat the MCP server as an adapter over existing domain APIs. It must not own banking records or access service databases directly.
5. Keep the initial MCP tool catalogue read-only: account overview, available balance, recent transactions, transfer status, and approved knowledge search.
6. Use MCP resources for approved product/help content and glossary information, and prompts for reviewed reusable assistance templates where useful.
7. Keep the MCP endpoint internal-only for the first release; do not expose it publicly through YARP.
8. Require authenticated MCP clients, trusted identity propagation, domain-level ownership checks, input/output validation, bounded results, timeouts, cancellation, correlation, audit, and secure transport.
9. Do not enable state-changing banking tools in the first release. Any future transfer capability requires a separate specification and explicit authenticated confirmation bound to the exact transfer details.
10. Keep MCP separate from OpenAI provider integration. The .NET AI Assistant remains the MCP client and controls tool execution; direct OpenAI-hosted remote MCP execution is not selected for the initial implementation.

## Rationale

- Standardizes AI-to-tool integration using an open protocol.
- Separates tool exposure from the AI Assistant's model/provider implementation.
- Allows future approved AI clients or internal systems to reuse the same MCP server.
- Preserves existing service ownership, APIs, authorization, and business invariants.
- Keeps identity, tool allowlisting, execution, auditing, and approval policy under SmartBank application control.

## Consequences

### Benefits

- Reusable, discoverable tool contracts.
- Less provider-specific coupling in the AI Assistant.
- Clear separation between domain APIs and AI-facing tool exposure.
- A path to add approved tools and resources without redesigning the banking services.

### Trade-offs

- Adds another deployable service, protocol surface, authentication boundary, and operational component.
- Requires careful versioning and compatibility testing for the MCP SDK and protocol.
- MCP does not replace domain API authorization, business rules, or audit requirements.
- The team must prevent tool overexposure, prompt injection, confused-deputy behavior, and accidental sensitive-data disclosure.

## Alternatives considered

1. **Direct Microsoft.Extensions.AI functions only:** simpler for a small fixed tool set, but less standardized and reusable across different AI clients.
2. **Expose MCP from every banking microservice:** rejected initially because it duplicates protocol endpoints and expands the attack surface. A dedicated MCP adapter can aggregate a small allowlisted surface while domain APIs remain authoritative.
3. **Let OpenAI Responses API connect directly to the remote MCP server:** supported by OpenAI, but not selected initially because SmartBank wants its .NET Assistant to control identity propagation, filtering, execution, and auditing.
4. **No MCP:** viable, but misses the interoperability and reusable tool-contract benefits we want to evaluate in this project.

## Implementation references

- [Official MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk)
- [MCP C# SDK getting started](https://csharp.sdk.modelcontextprotocol.io/concepts/getting-started.html)
- [MCP C# SDK Streamable HTTP transport](https://csharp.sdk.modelcontextprotocol.io/v2/concepts/transports/transports.html)
- [OpenAI MCP server integration](https://developers.openai.com/api/docs/guides/tools-connectors-mcp)

