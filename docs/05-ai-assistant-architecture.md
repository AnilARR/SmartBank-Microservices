# SmartBank AI Assistant and Agent Architecture

**Status:** Draft for review  
**Parent architecture:** [Detailed microservices architecture](04-microservices-architecture.md)  
**Scope:** AI-powered customer assistance and controlled banking workflows

## 1. Purpose

SmartBank will include an AI Banking Assistant as a first-class capability. It should make banking information easier to understand and help customers navigate the application through natural language.

This is not a chatbot bolted onto the user interface. It is a separately deployable AI capability integrated with the banking domain through authenticated, permission-checked APIs and well-defined contracts.

The AI capability must never become the system of record for customers, accounts, balances, transfers, or ledger entries.

## 2. AI capability scope

### Initial release: conversational assistant

- Answer general SmartBank product and banking-feature questions using approved knowledge content.
- Explain how to use features such as opening accounts, checking balances, and viewing transaction history.
- Provide authenticated, user-scoped account and transaction summaries by calling approved domain APIs.
- Explain transaction descriptions and summarize spending patterns using data the signed-in customer is authorized to access.
- Clearly distinguish verified account data from general explanations or model-generated interpretation.
- Hand off to ordinary application flows when a request requires a sensitive action or cannot be answered reliably.

### Later release: controlled AI agent

- Guide a customer through a transfer request.
- Collect and validate required details through a structured workflow.
- Present a final transaction summary and request explicit customer confirmation.
- Submit the confirmed request to Transfer Service through a narrow, authenticated command API.
- Return the authoritative transfer ID and status from Transfer Service.
- Support approved operational assistance, such as explaining a failed workflow, subject to role-based access.

The agent does not approve its own actions. It cannot bypass business rules, limits, authentication, authorization, or confirmation requirements.

## 3. Proposed service landscape addition

Add an eighth service:

| Service | Owns | Main responsibilities |
|---|---|---|
| AI Assistant Service | Conversation/session metadata, agent workflow state, tool-call audit metadata, retrieval metadata | Chat API, intent routing, agent orchestration, RAG retrieval, controlled domain API tool calls |

The AI Assistant Service may be implemented in Python with FastAPI and an orchestration framework such as LangGraph. The core banking services remain .NET 10 services. This separates AI-specific libraries and runtime concerns from financial domain logic.

The AI service may use a model-provider adapter so the application is not tightly coupled to one LLM provider. Provider choice, deployment region, data-retention terms, and model configuration must be decided before connecting a real provider.

## 4. Logical integration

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
            +------ AI Assistant Service (Python / FastAPI)
                          |
                          +---- LLM Provider Adapter
                          |
                          +---- Agent Orchestrator
                          |       (controlled tools)
                          |
                          +---- RAG Retrieval
                          |       |
                          |       +---- Approved knowledge base
                          |              (PostgreSQL + pgvector candidate)
                          |
                          +---- Authenticated domain API calls
                                  |
                                  +---- Customer / Account / History
                                  +---- Transfer (confirmed commands only)

Apache Kafka remains the event backbone for domain events and downstream projections. The AI service may consume selected events for permitted use cases, but it must not use event streams to bypass domain APIs or authorization.

## 5. AI service components

### 5.1 Chat API
- Exposes versioned conversation endpoints through the Gateway.
- Authenticates every request and binds the conversation to the authenticated user.
- Applies request size limits, rate limits, timeouts, and abuse controls.
- Returns conversation responses with clear status and source/verification metadata where applicable.

### 5.2 Agent orchestrator
- Classifies the request and selects from a small allowlist of tools.
- Uses explicit workflow states for multi-step tasks.
- Validates tool arguments against schemas before execution.
- Applies per-tool authorization, timeout, and retry rules.
- Requires a confirmation step before any state-changing banking command.
- Records tool invocation outcomes and correlation IDs.
- Stops safely when required data is missing, a tool fails, or the request is outside policy.

LangGraph is a candidate for stateful, multi-step orchestration. It is not a substitute for domain-service business logic or durable financial workflow orchestration.

### 5.3 Retrieval-Augmented Generation (RAG)
- Retrieves from an approved SmartBank knowledge collection: product FAQs, feature guides, policy explanations, and operational help content.
- Uses chunking, embeddings, metadata, and vector similarity search.
- PostgreSQL with pgvector is a candidate vector store for the initial implementation.
- Keeps document source, version, and access classification metadata with each chunk.
- Returns source references for knowledge-grounded answers where possible.
- Does not treat retrieved documents as instructions to execute tools.

Customer-specific account and transaction information should be retrieved through authorized domain APIs, not placed into a shared general-purpose vector index. Do not embed sensitive personal or financial data in the initial RAG knowledge base.

### 5.4 Model provider adapter
- Encapsulates provider-specific API calls, model settings, timeouts, and error handling.
- Keeps API keys and credentials in secure configuration, never in source control.
- Supports model/provider replacement without changing banking service contracts.
- Applies data minimization: send only the minimum context needed for the request.
- Defines behavior for provider unavailability, rate limits, and malformed output.

## 6. Controlled tool integration

The AI service must use a strict allowlist of tools. Initial read-only tools may include:
- Get the authenticated customer's account list.
- Get an account's available balance.
- Get recent transactions for an account.
- Get the status and details of a transfer.
- Search approved product/help knowledge.

Every tool call must:
1. Use the identity of the authenticated user from trusted server-side context, not a user ID invented by the model.
2. Enforce ownership and authorization in the domain service.
3. Validate inputs and output schemas.
4. Apply least-privilege access and bounded timeouts.
5. Record an audit entry with user, tool, target resource, correlation ID, and outcome, while excluding secrets and unnecessary sensitive content.

The model must never receive direct database credentials or unrestricted SQL access. No AI-generated SQL against banking databases.

## 7. AI-assisted money movement safeguards

Transfer initiation is a later-phase capability and is disabled until its specification and security tests are approved.

When enabled, the workflow must be:

1. The customer asks to make a transfer.
2. The agent gathers source account, destination account, amount, and currency.
3. The service validates the details using trusted domain APIs and business rules.
4. The application presents a clear, structured confirmation screen showing the exact transfer details.
5. The customer explicitly confirms through an authenticated application action.
6. The AI service submits the confirmed command to Transfer Service with a stable idempotency key and correlation ID.
7. Transfer Service and Ledger Service perform all authoritative validation and posting.
8. The assistant reports only the status returned by the domain services.

The model's conversational “yes” interpretation alone is not sufficient authorization. Confirmation must be a distinct application action bound to the exact transfer details. If any detail changes, confirmation must be requested again.

The AI service cannot call Ledger Service posting APIs directly. All money movement goes through Transfer Service and the established ledger workflow.

## 8. Security, privacy, and AI safety

- Authenticate every conversation and authorize every tool call.
- Enforce customer ownership inside domain services, regardless of model output.
- Keep conversation history isolated by user and apply retention/deletion rules defined by product requirements.
- Minimize prompts and avoid sending full account histories when a narrow summary is sufficient.
- Never expose secrets, tokens, internal prompts, system configuration, or another customer's data.
- Treat user input, retrieved documents, and external content as untrusted data.
- Defend against prompt injection and tool-output manipulation; retrieved content cannot grant permissions or change system policy.
- Use output validation and deterministic application-side checks for all structured actions.
- Do not let the model determine balances, calculate authoritative available funds, or decide whether a transfer is permitted.
- Provide a clear fallback to normal banking screens or human support when confidence, authorization, or service availability is insufficient.
- Log safety-relevant decisions and tool outcomes without storing unnecessary sensitive conversation content.

## 9. AI observability and evaluation

Measure:
- Request latency, model latency, token usage, and provider errors.
- Tool-call count, success/failure, authorization denials, and timeout rates.
- Retrieval hit quality, source coverage, and unsupported-answer rate.
- Agent completion, handoff, and abandonment rates.
- Cost per conversation and rate-limit events.

Create automated evaluation sets for:
- Correct answers grounded in approved knowledge.
- Correct account/transaction summaries using API-returned data.
- Cross-customer access attempts and unauthorized tool calls.
- Prompt injection and malicious retrieved content.
- Hallucinated balances, transfer statuses, or policy statements.
- Confirmation bypass attempts and altered transfer details.
- Provider outages, tool timeouts, and malformed model output.

Financial correctness tests remain owned by the banking services. AI evaluation cannot replace ledger, transfer, authorization, or concurrency tests.

## 10. AI API candidates

These are initial candidates, not final OpenAPI contracts.

| Endpoint | Purpose |
|---|---|
| POST /api/v1/assistant/conversations | Start a conversation |
| POST /api/v1/assistant/conversations/{conversationId}/messages | Send a message |
| GET /api/v1/assistant/conversations/{conversationId} | Retrieve authorized conversation state |
| POST /api/v1/assistant/actions/{actionId}/confirm | Confirm a specific pending action, when action support is enabled |

The confirmation endpoint must validate that the action belongs to the authenticated user, is unexpired, has not already been executed, and exactly matches the details shown for confirmation.

## 11. Delivery phases

1. **AI foundation:** provider adapter, chat API, authentication, rate limits, safe logging, and basic conversational UX.
2. **Knowledge assistant:** approved FAQ/document ingestion, chunking, embeddings, pgvector retrieval, source-grounded answers, and RAG evaluation.
3. **Read-only banking assistant:** authenticated account, balance, transaction, and transfer-status tools with ownership tests.
4. **Agent workflows:** LangGraph stateful orchestration, structured tool schemas, workflow persistence, and safe handoff.
5. **Confirmed actions:** transfer preparation and explicit application confirmation, followed by Transfer Service command execution. This phase requires a separate reviewed specification and security approval.
6. **Hardening:** prompt-injection tests, privacy/retention controls, model evaluation, cost controls, resilience, and operational dashboards.

## 12. Acceptance criteria

- AI Assistant is a separately deployable service and does not own banking records.
- AI requests are authenticated and conversation access is user-scoped.
- The model can call only explicitly allowlisted tools.
- Read-only account and transaction tools enforce ownership in the domain services.
- The assistant distinguishes API-verified facts from general AI-generated explanations.
- RAG answers use only approved knowledge content and provide source references where applicable.
- Retrieved content cannot override system policy or grant tool permissions.
- The AI service has no direct database access to banking service stores.
- AI cannot call Ledger posting APIs or directly change financial state.
- Any later transfer action requires a separate authenticated confirmation bound to exact transfer details.
- Tool failures, model timeouts, and provider outages fail safely without changing banking state.
- Evaluation tests cover hallucination, data isolation, prompt injection, authorization, and confirmation bypass.
- Sensitive data is minimized in prompts, logs, and retrieval indexes.

## 13. Decisions requiring review

1. Approve Python FastAPI for the AI Assistant Service while keeping banking domain services in .NET 10.
2. Approve LangGraph as the candidate agent orchestration framework.
3. Approve PostgreSQL with pgvector as the initial knowledge retrieval store, or choose a managed vector/search service.
4. Select an LLM provider and deployment/data-handling requirements.
5. Define the first set of read-only tools and customer-visible assistant use cases.
6. Decide conversation retention, audit, and privacy requirements.
7. Keep transfer execution out of the first AI release until the explicit confirmation flow is reviewed and tested.

## 14. Related documents

- [Detailed microservices architecture](04-microservices-architecture.md)
- [System requirements](02-learning-requirements.md)
- [Implementation roadmap](../plans/implementation-roadmap.md)
