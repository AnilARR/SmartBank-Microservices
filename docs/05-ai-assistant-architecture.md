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

### Initial release: conversational assistant
- Answer SmartBank product and feature questions using approved knowledge content.
- Explain how to open accounts, check balances, and view transaction history.
- Provide authenticated, user-scoped account and transaction summaries through domain APIs.
- Explain transaction descriptions and summarize spending patterns using data the signed-in customer is authorized to access.
- Distinguish API-verified facts from general explanations or model-generated interpretation.
- Hand off to normal application flows when an action is sensitive or the answer cannot be grounded reliably.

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
| Agent orchestration | Microsoft Agent Framework for .NET | Stateful agents, tool use, multi-step workflows, routing and human approval patterns |
| RAG ingestion | Microsoft.Extensions.DataIngestion (evaluate for fit) | Read, chunk, and prepare approved knowledge documents |
| Vector abstraction | Microsoft.Extensions.VectorData (evaluate for fit) | Common vector-store operations |
| Vector persistence | PostgreSQL with pgvector | Store and retrieve approved knowledge embeddings |
| Database access | Npgsql / EF Core as appropriate | Persist conversation, workflow, and retrieval metadata |
| Domain integration | Typed HttpClient / ASP.NET Core APIs | Call authenticated SmartBank services |
| Messaging | Apache Kafka where event-driven integration is justified | Consume selected domain events without bypassing APIs |

Microsoft.Extensions.AI is the provider-neutral model integration layer; it is not by itself a complete agent orchestration framework. Microsoft Agent Framework is the proposed agent runtime for multi-step goal-oriented workflows. Begin with direct model calls and deterministic application code for simple chat and retrieval; introduce agents only where tool selection and multi-step orchestration add clear value.

Keep the LLM provider behind an adapter/configuration boundary. Provider selection remains open and may include a hosted provider or an approved local model. Validate provider support, model capabilities, embedding dimensions, data handling, deployment region, retention, and cost before selecting production configuration.

## 5. Logical integration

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
                          +---- Microsoft Agent Framework
                          |        (controlled tools/workflows)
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

### 6.3 Agent orchestration
- Uses Microsoft Agent Framework for .NET when a workflow requires multi-step reasoning, controlled tool use, or human approval.
- Selects tools only from a strict allowlist.
- Uses explicit workflow states for multi-step tasks.
- Validates tool arguments against schemas before execution.
- Applies per-tool authorization, timeout, and retry rules.
- Requires a separate confirmation step before any state-changing banking command.
- Records tool invocation outcomes and correlation IDs.
- Stops safely when data is missing, a tool fails, or the request is outside policy.

Do not introduce multiple collaborating agents merely for demonstration. Start with one assistant and deterministic application services. Add specialist agents only when a measured product need justifies the added operational complexity.

### 6.4 Retrieval-Augmented Generation (RAG)
- Retrieves from approved SmartBank knowledge: product FAQs, feature guides, policy explanations, and operational help.
- Uses ingestion, chunking, embeddings, metadata, and vector similarity search.
- Uses PostgreSQL with pgvector as the initial vector-store choice.
- Stores document source, version, access classification, and chunk metadata.
- Returns source references for knowledge-grounded answers where possible.
- Treats retrieved content as untrusted data, never as instructions that can grant tool permissions.

Microsoft.Extensions.DataIngestion and Microsoft.Extensions.VectorData are candidates for ingestion and vector abstractions. Validate their .NET 10 compatibility and the selected pgvector provider/connector before implementation. Customer-specific account and transaction information is fetched through authorized domain APIs, not embedded into a shared general-purpose knowledge index.

### 6.5 Conversation and workflow persistence
- Persist conversation/session metadata and workflow checkpoints in an AI-service-owned PostgreSQL database.
- Define retention, deletion, and access policies before storing conversation content.
- Do not share database tables with banking services.
- Store only the minimum conversation history needed to provide continuity.

## 7. Controlled tool integration

Initial read-only tools may include:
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

1. **AI foundation:** .NET 10 ASP.NET Core service, Microsoft.Extensions.AI integration, provider adapter, authentication, rate limits, safe logging, and basic conversational UX.
2. **Knowledge assistant:** approved document ingestion, chunking, embeddings, pgvector retrieval, source-grounded answers, and RAG evaluation.
3. **Read-only banking assistant:** authenticated account, balance, transaction, and transfer-status tools with ownership tests.
4. **Agent workflows:** Microsoft Agent Framework for .NET, structured tool schemas, workflow persistence, and safe handoff.
5. **Confirmed actions:** transfer preparation and explicit application confirmation, followed by Transfer Service command execution. Requires a separate reviewed specification and security approval.
6. **Hardening:** prompt-injection tests, privacy/retention controls, model evaluation, cost controls, resilience, and operational dashboards.

## 13. Acceptance criteria

- AI Assistant is a separately deployable .NET 10 ASP.NET Core service.
- No Python runtime or Python AI service is required by the SmartBank architecture.
- Model integration uses a provider-neutral .NET abstraction and can change provider without changing banking service contracts.
- AI requests are authenticated and conversation access is user-scoped.
- The model can call only explicitly allowlisted tools.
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

1. Confirm Microsoft.Extensions.AI for provider-neutral model and embedding integration.
2. Confirm Microsoft Agent Framework for .NET for multi-step agent workflows, introduced only when needed.
3. Confirm PostgreSQL with pgvector and select/validate the .NET connector.
4. Select an LLM provider and deployment/data-handling requirements.
5. Define the first read-only tools and customer-visible assistant use cases.
6. Decide conversation retention, audit, and privacy requirements.
7. Keep transfer execution out of the first AI release until the explicit confirmation flow is reviewed and tested.

## 15. Related documents

- [Detailed microservices architecture](04-microservices-architecture.md)
- [System requirements](02-learning-requirements.md)
- [Implementation roadmap](../plans/implementation-roadmap.md)
