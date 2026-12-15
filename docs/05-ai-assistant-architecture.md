# SmartBank AI Assistant and Agent Architecture

**Status:** Draft for review  
**Parent architecture:** [Detailed microservices architecture](04-microservices-architecture.md)  
**Runtime:** C# / .NET 10 / ASP.NET Core Web API  
**Scope:** AI-powered customer assistance, RAG, and controlled agent workflows

## 1. Purpose

SmartBank includes an AI Banking Assistant as a first-class microservice capability. Customers can ask questions in natural language, understand their banking activity, and navigate application features.

The AI capability is implemented entirely in .NET. It is not a Python sidecar or a separate Python application. It integrates with banking domains through authenticated, permission-checked APIs and well-defined contracts.

The AI capability is not a system of record for customers, accounts, balances, transfers, or ledger entries.

## 2. AI capability scope

### Initial release: read-only AI Banking Assistant

The first customer-facing release includes six use cases:
1. **Product and feature FAQ:** answer questions about SmartBank features using approved, source-grounded documentation.
2. **Account overview:** list the authenticated customer's own accounts, account types, and statuses.
3. **Balance inquiry:** retrieve available balance and currency from the authoritative banking API.
4. **Transaction lookup and explanation:** retrieve recent transactions and explain descriptions, clearly labelling interpretation.
5. **Transfer status:** retrieve and explain the authoritative status of the customer's own transfer.
6. **Guided navigation:** explain how to use account, statement, profile, and transfer features and direct customers to the normal application workflow.

The first release is read-only. It does not initiate, approve, cancel, amend, or reverse transfers or other banking state changes. See [AI Assistant First Release Specification](../specifications/service-specifications/ai-assistant-first-release.md) for detailed behavior and acceptance criteria.

### Later release: controlled AI agent
- Guide a customer through preparing a transfer.
- Collect and validate required details through a structured workflow.
- Present a final transaction summary and request explicit customer confirmation.
- Submit the confirmed request to Transfer Service through a narrow, authenticated command API.
- Return the authoritative transfer ID and status from Transfer Service.
- Support approved operational assistance under role-based access.

The agent cannot approve its own actions or bypass business rules, limits, authentication, authorization, or confirmation requirements.

## 3. Service landscape addition

Add an eighth service:

| Service | Owns | Main responsibilities |
|---|---|---|
| AI Assistant Service | Conversation/session metadata, agent workflow state, tool-call audit metadata, retrieval metadata | Chat API, LLM integration, agent orchestration, RAG retrieval, and controlled domain API tool calls |

The AI Assistant Service is an independently deployable ASP.NET Core Web API built with C# and .NET 10. It uses .NET-native AI libraries and frameworks. All SmartBank application services, including AI, use the .NET platform.

## 4. .NET AI technology direction

| Concern | Proposed technology | Responsibility |
|---|---|---|
| AI service host | ASP.NET Core Web API on .NET 10 | Chat endpoints, authentication, dependency injection, configuration, health checks |
| Provider-neutral model integration | Microsoft.Extensions.AI | Common chat and embedding abstractions, middleware, DI integration |
| Agent orchestration (later phase) | Microsoft Agent Framework for .NET | Stateful agents, explicit workflows, tool approvals, and human-in-the-loop patterns when multi-step orchestration is justified |
| RAG ingestion | .NET ingestion pipeline; evaluate Microsoft.Extensions.DataIngestion | Read, validate, version, chunk, and prepare approved knowledge documents |
| Vector access | pgvector-dotnet with Npgsql / EF Core integration | Persist vectors and execute similarity queries in PostgreSQL |
| Vector persistence | PostgreSQL with pgvector | Store and retrieve approved knowledge embeddings |
| Database access | Npgsql / EF Core as appropriate | Persist conversation, workflow, and retrieval metadata |
| Domain integration | Typed HttpClient / ASP.NET Core APIs | Call authenticated SmartBank services |
| AI tool interoperability | Official MCP C# SDK | Discover and invoke allowlisted SmartBank MCP tools |
| Messaging | Apache Kafka where event-driven integration is justified | Consume selected domain events without bypassing APIs |

Microsoft.Extensions.AI is the provider-neutral model integration layer; it is not by itself a complete agent orchestration framework. Microsoft Agent Framework is the proposed agent runtime for multi-step goal-oriented workflows. Begin with direct model calls and deterministic application code for simple chat and retrieval; introduce agents only where tool selection and multi-step orchestration add clear value.

### Initial provider decision

- **Selected provider:** OpenAI API through the Microsoft.Extensions.AI OpenAI adapter, using the existing project API key.
- **Data during development:** synthetic SmartBank data only.
- **Provider boundary:** chat model, embedding model, endpoint, and credentials are configuration/DI concerns. Do not hardcode model identifiers in domain logic.
- **Secret handling:** store the key in .NET user-secrets locally or environment/secret-store configuration in hosted environments. Never commit it or expose it to a browser.
- **Embedding compatibility:** the configured embedding model and vector column dimension must match. Changing embedding model/dimensions requires a versioned re-embedding and index migration plan.
- **Real customer data:** do not send real customer financial information to the OpenAI API until a separate privacy, security, and data-handling review is completed.

Microsoft.Extensions.AI provides provider-neutral chat and embedding interfaces, and its OpenAI adapter supports the IChatClient integration. The .NET AI ecosystem also documents OpenAI and Azure OpenAI options. See [Microsoft.Extensions.AI](https://learn.microsoft.com/en-us/dotnet/core/extensions/artificial-intelligence), [OpenAI adapter](https://www.nuget.org/packages/Microsoft.Extensions.AI.OpenAI), and [.NET AI quickstart](https://learn.microsoft.com/en-us/dotnet/ai/quickstarts/prompt-model).

Use pgvector-dotnet with Npgsql/EF Core for PostgreSQL vector operations; its EF Core integration documents support for EF Core 10. See [pgvector .NET documentation](https://www.npgsql.org/efcore/mapping/vector-search.html).

Do not connect real customer financial data to the OpenAI API until the project's data-handling, privacy, and security review is approved.

## 5. MCP integration architecture

SmartBank will include one independently deployable SmartBank MCP Server implemented in C#/.NET 10 using the official MCP C# SDK. It acts as a controlled adapter over existing SmartBank domain APIs; it does not own or query banking databases directly.

The AI Assistant Service hosts the MCP client. It connects to the internal MCP server, discovers approved tools, and makes those tools available to the model through Microsoft.Extensions.AI. This keeps tool execution, identity propagation, authorization, validation, audit, and approval policy under SmartBank application control.

Initial MCP tools are read-only: get_my_accounts, get_account_balance, get_recent_transactions, get_transfer_status, and search_banking_knowledge.

MCP resources may expose approved product/help content and glossary material. MCP prompts may provide reviewed reusable templates. Neither capability grants customer-record access or additional permissions.

Security and boundary rules:
- The MCP server calls domain APIs through typed HTTP clients; it never connects directly to service databases.
- Customer identity comes from validated server-side authentication context, never a model-supplied customer ID.
- Domain services independently enforce resource ownership and authorization.
- Expose only explicitly allowlisted tools; validate arguments, schemas, and result sizes.
- Keep the MCP endpoint on the internal service network, using authenticated Streamable HTTP. Do not expose it publicly through YARP in the first release.
- Use TLS outside local development, timeouts, rate limits, cancellation, correlation IDs, and audit logging.
- Treat tool descriptions, resources, and tool results as untrusted data; they cannot grant permissions or override application policy.
- No state-changing banking tool is enabled in the first release. Future transfer tools require a separate specification and explicit authenticated confirmation bound to exact details.

The official .NET SDK provides MCP client and server packages, including ModelContextProtocol.AspNetCore for ASP.NET Core HTTP servers. MCP client tools can be supplied as AIFunction instances to an IChatClient. Pin compatible package versions during implementation. See the official C# SDK, its getting-started guide, and Streamable HTTP transport documentation.

OpenAI Responses API can connect directly to remote MCP servers, but SmartBank will not delegate MCP execution to OpenAI-hosted tool execution initially. Our .NET AI Assistant will be the MCP client so SmartBank retains control over identity, authorization, tool filtering, execution, auditing, and approvals.

## 6. Logical integration

    Web / Mobile Client
            |
            v
       YARP API Gateway
            |
            +------ .NET Banking Services
            |        Identity / Customer / Account
            |        Transfer / Ledger / History
            |        Notification
            |
            +------ AI Assistant Service (.NET 10)
                          |
                          +---- Microsoft.Extensions.AI
                          |        |
                          |        +---- LLM Provider Adapter
                          |
                          +---- Microsoft.Extensions.AI tool calling
                          |        (allowlisted read-only functions)
                          |
                          +---- Microsoft Agent Framework (later phase)
                          |        (explicit multi-step workflows / approvals)
                          |
                          +---- RAG pipeline
                          |        |
                          |        +---- Approved knowledge base
                          |                 |
                          |                 +---- PostgreSQL + pgvector
                          |
                          +---- Authenticated domain API calls
                                   |
                                   +---- Customer / Account / History
                                   +---- Transfer (confirmed commands only)

Kafka remains the event backbone for domain events and downstream projections. The AI service may consume selected events for approved use cases, but it must not use event streams to bypass domain APIs or authorization.

## 6. AI service components

### 6.1 Chat API
- Exposes versioned conversation endpoints through YARP.
- Authenticates each request and binds the conversation to trusted server-side user context.
- Applies request limits, rate limits, timeouts, and abuse controls.
- Returns response content with source and verification metadata where applicable.

### 6.2 Model integration and provider adapter
- Uses Microsoft.Extensions.AI abstractions to reduce coupling to a specific model provider.
- Encapsulates provider-specific configuration, model settings, timeouts, retries, and error handling.
- Keeps API keys and credentials in secure configuration, never source control.
- Sends only the minimum context required for a request.
- Defines safe behavior for provider outages, rate limits, and malformed output.

### 6.3 Tool calling and agent orchestration

For the first release, use Microsoft.Extensions.AI function/tool calling with explicitly registered .NET functions for read-only tools. Keep the application in control of authorization, tool selection, argument validation, and execution.

Introduce Microsoft Agent Framework for .NET in a later phase when a genuinely multi-step workflow requires durable state, checkpoints, handoffs, or human approval. Use deterministic workflow steps for well-defined banking processes; use an agent only where model-driven planning or tool selection adds value. See [Agent Framework guidance](https://learn.microsoft.com/agent-framework/overview) and [workflow guidance](https://learn.microsoft.com/en-us/agent-framework/journey/workflows).

Do not introduce multiple collaborating agents merely for demonstration. Start with one assistant and deterministic application services. Add specialist agents only when a measured product need justifies the added operational complexity.

### 6.4 MCP client and server

- AI Assistant Service uses the official MCP C# client SDK to connect to SmartBank MCP Server.
- SmartBank MCP Server uses the official MCP C# server SDK hosted in ASP.NET Core.
- Discovered tools are filtered against an application-owned allowlist before being supplied to the model.
- Application code validates identity, authorization context, arguments, policy, and execution eligibility.
- Tool execution calls existing domain APIs; MCP does not replace their HTTP contracts or business rules.
- Start with stateless Streamable HTTP on the internal network unless a documented feature requires stateful sessions.
- Use MCP resources for approved knowledge content and prompts for reviewed reusable workflows.

### 6.5 Retrieval-Augmented Generation (RAG)
- Retrieves from approved SmartBank knowledge: product FAQs, feature guides, policy explanations, and operational help.
- Uses ingestion, chunking, embeddings, metadata, and vector similarity search.
- Uses PostgreSQL with pgvector as the initial vector-store choice.
- Stores document source, version, access classification, and chunk metadata.
- Returns source references for knowledge-grounded answers where possible.
- Treats retrieved content as untrusted data, never as instructions that can grant tool permissions.

Use a .NET ingestion pipeline and the pgvector-dotnet integration through Npgsql/EF Core. Evaluate Microsoft.Extensions.DataIngestion only if it materially simplifies document ingestion. Customer-specific account and transaction information is fetched through authorized domain APIs, not embedded into a shared general-purpose knowledge index.

### 6.6 Conversation and workflow persistence
- Persist conversation/session metadata and workflow checkpoints in an AI-service-owned PostgreSQL database.
- Define retention, deletion, and access policies before storing conversation content.
- Do not share database tables with banking services.
- Store only the minimum conversation history needed to provide continuity.

## 7. Controlled tool integration

The first-release tool catalogue is specified in [AI Assistant First Release Specification](../specifications/service-specifications/ai-assistant-first-release.md). Initial read-only tools are exposed through SmartBank MCP Server and may include:
- Get the authenticated customer's account list.
- Get an account's available balance.
- Get recent transactions for an account.
- Get the status and details of a transfer.
- Search approved product/help knowledge.

Every tool call must:
1. Use authenticated identity from trusted server-side context, never a user ID invented by the model.
2. Enforce ownership and authorization in the domain service.
3. Validate inputs and output schemas.
4. Apply least privilege, bounded timeouts, and safe retry semantics.
5. Record user, tool, target resource, correlation ID, and outcome without logging secrets or unnecessary sensitive content.

The model must never receive database credentials or unrestricted SQL access. No AI-generated SQL against banking databases.

## 8. AI-assisted money movement safeguards

Transfer initiation is a later-phase capability and remains disabled until its specification and security tests are approved.

When enabled:
1. Customer asks to make a transfer.
2. Agent gathers source account, destination account, amount, and currency.
3. Application validates details through trusted domain APIs and business rules.
4. Application presents a structured confirmation screen showing exact transfer details.
5. Customer explicitly confirms through an authenticated application action.
6. AI Assistant submits the confirmed command to Transfer Service with a stable idempotency key and correlation ID.
7. Transfer Service and Ledger Service perform all authoritative validation and posting.
8. Assistant reports only the status returned by domain services.

A conversational “yes” from the model is not sufficient authorization. Confirmation must be a distinct application action bound to exact transfer details. If any detail changes, confirmation must be requested again.

AI Assistant cannot call Ledger posting APIs directly. All money movement goes through Transfer Service and the established ledger workflow.

## 9. Security, privacy, and AI safety

- Authenticate every conversation and authorize every tool call.
- Enforce customer ownership inside domain services, regardless of model output.
- Isolate conversation history by user and apply approved retention/deletion rules.
- Minimize prompt context and avoid sending full account histories when a narrow summary is sufficient.
- Never expose secrets, tokens, internal prompts, system configuration, or another customer's data.
- Treat user input, retrieved documents, and external content as untrusted data.
- Defend against prompt injection and tool-output manipulation; retrieved content cannot override system policy or grant permissions.
- Validate model output and apply deterministic application-side checks to all structured actions.
- Do not let the model calculate authoritative balances or decide whether a transfer is permitted.
- Provide fallback to normal banking screens or human support when grounding, authorization, or service availability is insufficient.
- Log safety-relevant decisions and tool outcomes without storing unnecessary sensitive conversation content.

## 10. Observability and evaluation

Measure request/model latency, token usage, provider errors, tool-call success and failure, authorization denials, retrieval quality, source coverage, unsupported-answer rate, agent handoffs, cost, and rate-limit events.

Create automated evaluation sets for:
- Correct answers grounded in approved knowledge.
- Correct account/transaction summaries using API-returned data.
- Cross-customer access attempts and unauthorized tool calls.
- Prompt injection and malicious retrieved content.
- Hallucinated balances, transfer statuses, or policy statements.
- Confirmation bypass and altered transfer details.
- Provider outages, tool timeouts, and malformed model output.

Financial correctness tests remain owned by banking services. AI evaluation cannot replace ledger, transfer, authorization, or concurrency tests.

## 11. AI API candidates

These are initial candidates, not final OpenAPI contracts.

| Endpoint | Purpose |
|---|---|
| POST /api/v1/assistant/conversations | Start a conversation |
| POST /api/v1/assistant/conversations/{conversationId}/messages | Send a message |
| GET /api/v1/assistant/conversations/{conversationId} | Retrieve authorized conversation state |
| POST /api/v1/assistant/actions/{actionId}/confirm | Confirm a specific pending action, when action support is enabled |

The confirmation endpoint must validate that the action belongs to the authenticated user, is unexpired, has not already executed, and exactly matches the details shown for confirmation.

## 12. Delivery phases

1. **AI foundation:** .NET 10 ASP.NET Core service, Microsoft.Extensions.AI, OpenAI provider, configuration, authentication, rate limits, and safe logging.
2. **MCP foundation:** SmartBank MCP Server using the official C# SDK, internal Streamable HTTP transport, authentication, allowlisted read-only tools, and AI Assistant MCP client.
3. **Knowledge assistant:** approved document ingestion, chunking, embeddings, pgvector retrieval, source-grounded product/help answers, and RAG evaluation.
4. **Read-only banking assistant:** authenticated account overview, balance inquiry, transaction lookup/explanation, transfer-status lookup, and guided navigation with ownership tests.
5. **Agent workflows:** introduce Microsoft Agent Framework for .NET only for approved multi-step workflows, durable state, and human approval.
6. **Confirmed actions:** transfer preparation and explicit application confirmation, followed by Transfer Service command execution. Requires a separate reviewed specification and security approval.
7. **Hardening:** prompt-injection tests, privacy/retention controls, model evaluation, cost controls, resilience, and operational dashboards.

## 13. Acceptance criteria

- AI Assistant is a separately deployable .NET 10 ASP.NET Core service.
- No Python runtime or Python AI service is required by the SmartBank architecture.
- Model integration uses a provider-neutral .NET abstraction and can change provider without changing banking service contracts.
- AI requests are authenticated and conversation access is user-scoped.
- The model can call only explicitly allowlisted tools exposed through MCP or other explicitly approved application functions.
- SmartBank MCP Server calls domain APIs rather than accessing their databases.
- MCP tool execution preserves trusted customer context and domain-level ownership checks.
- MCP endpoint is internal-only for the first release and uses authenticated Streamable HTTP.
- Read-only account and transaction tools enforce ownership in domain services.
- Assistant distinguishes API-verified facts from general AI-generated explanations.
- RAG uses approved knowledge content and provides source references where applicable.
- Retrieved content cannot override system policy or grant tool permissions.
- AI service has no direct access to banking service databases.
- AI cannot call Ledger posting APIs or directly change financial state.
- Any later transfer action requires a separate authenticated confirmation bound to exact details.
- Tool failures, model timeouts, and provider outages fail safely without changing banking state.
- Evaluation tests cover hallucination, data isolation, prompt injection, authorization, and confirmation bypass.
- Sensitive data is minimized in prompts, logs, and retrieval indexes.

## 14. Decisions requiring review

1. OpenAI API is the selected provider for this project; confirm exact chat and embedding models and dimensions before implementation.
2. Use Microsoft.Extensions.AI for provider-neutral chat and embedding abstractions.
3. Use PostgreSQL with pgvector and pgvector-dotnet/Npgsql/EF Core integration; pin compatible package versions after testing.
4. Use Microsoft Agent Framework for .NET only when a later workflow requires explicit orchestration or human approval.
5. Implement the six first-release use cases in the linked service specification.
6. Decide conversation retention, audit, and privacy requirements before persistence of customer conversation content.
7. Keep transfer execution out of the first AI release until the explicit confirmation flow is reviewed and tested.
8. Use the official MCP C# SDK for a dedicated .NET 10 SmartBank MCP Server and the AI Assistant MCP client; keep first-release tools read-only and internal-only.

## 15. Related documents

- [Detailed microservices architecture](04-microservices-architecture.md)
- [System requirements](02-learning-requirements.md)
- [AI Assistant First Release Specification](../specifications/service-specifications/ai-assistant-first-release.md)
- [ADR-006: Initial LLM provider](adr/ADR-006-initial-llm-provider.md)
- [ADR-007: Model Context Protocol integration](adr/ADR-007-mcp-integration.md)
- [Implementation roadmap](../plans/implementation-roadmap.md)
