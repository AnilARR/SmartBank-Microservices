# SmartBank AI Assistant — First Release Specification

**Status:** Draft for review  
**Parent architecture:** [AI Assistant and Agent Architecture](../docs/05-ai-assistant-architecture.md)  
**Service runtime:** C# / .NET 10 / ASP.NET Core Web API  
**Selected LLM provider:** OpenAI API, using the existing project API key for development with synthetic data  
**Retrieval store:** PostgreSQL with pgvector

## 1. Business purpose

Provide SmartBank customers with a conversational assistant that helps them understand SmartBank features and safely access their own account and transaction information without navigating multiple screens.

The assistant combines:
- RAG over approved SmartBank product/help documentation.
- Read-only, authenticated calls to SmartBank domain APIs.
- LLM-generated explanations that clearly distinguish source-backed facts from interpretation.

The assistant is a user experience and orchestration capability. It is not a banking system of record and does not make authoritative financial decisions.

## 2. Actors

- **Authenticated customer:** asks questions about SmartBank features, their accounts, balances, transactions, and transfer statuses.
- **Unauthenticated visitor:** may ask only general product/help questions explicitly approved for public access.
- **Support/operations user:** out of scope for this first release; requires separate role and data-access specification.
- **Administrator/content maintainer:** manages approved knowledge documents through a controlled ingestion process.

## 3. First-release use cases

### AI-UC-01 — SmartBank product and feature FAQ

Example questions:
- How do I open a new account?
- How can I see my transaction history?
- What does an account status mean?
- How do I contact support?

Behavior:
1. Retrieve relevant passages from approved SmartBank product/help content.
2. Generate a concise answer grounded in retrieved sources.
3. Return source titles/links when available.
4. If relevant approved content is not found, say that the information is unavailable and provide the normal support route.

### AI-UC-02 — Customer account overview

Example questions:
- Which accounts do I have?
- Show my account types and statuses.
- Which account is active?

Behavior:
1. Resolve customer identity from trusted authenticated request context.
2. Call the Account/Customer APIs through an allowlisted tool.
3. Return only accounts the domain service authorizes for that customer.
4. Do not infer or fabricate missing account fields.

### AI-UC-03 — Available balance inquiry

Example questions:
- What is my available balance?
- What is the balance of my current account?

Behavior:
1. Identify the requested account from the customer's authorized account list or ask a clarifying question.
2. Call the authoritative balance endpoint owned by Ledger Service (directly or through an approved Account API façade, as decided in the service contract).
3. Return the exact amount, currency, and as-of information supplied by the API.
4. Never calculate or estimate the authoritative balance using an LLM.

### AI-UC-04 — Recent transaction lookup and explanation

Example questions:
- Show my recent transactions.
- What was this debit for?
- Summarize my transactions this month.

Behavior:
1. Retrieve a bounded, paginated transaction set from Transaction History Service.
2. Apply server-side date, account, and pagination limits.
3. Present factual amounts, dates, currencies, and descriptions from API results.
4. Explain descriptions in plain language, but label interpretations as explanations, not confirmed merchant facts.
5. Do not infer sensitive traits or make unsupported judgments about customer behavior.

### AI-UC-05 — Transfer status and explanation

Example questions:
- Is my transfer complete?
- Why is my transfer pending?
- What does this transfer status mean?

Behavior:
1. Retrieve transfer details using an authorized Transfer Service API.
2. Explain only the returned status and documented status definitions.
3. If the status is unknown or still processing, do not claim success or failure.
4. Do not initiate, amend, cancel, or reverse a transfer in this release.

### AI-UC-06 — Guided navigation and contextual help

Example questions:
- How do I update my profile?
- Where can I find statements?
- How do I start a transfer in the app?

Behavior:
- Provide step-by-step instructions from approved content.
- Link or direct the customer to the existing application workflow.
- Do not execute state-changing actions.

## 4. Explicit first-release non-goals

- Initiating, approving, cancelling, or reversing money transfers.
- Creating or closing accounts.
- Updating customer profile or contact details.
- Making investment, lending, credit, tax, or regulated financial recommendations.
- Predicting fraud or making account restrictions.
- Providing support-agent access to multiple customers.
- Reading banking databases directly or generating SQL.
- Indexing customer-specific balances, transactions, identity documents, or personal data into the general RAG knowledge base.
- Multi-agent collaboration or autonomous background agents.

## 5. Proposed .NET implementation

| Concern | Initial implementation |
|---|---|
| Service | ASP.NET Core Web API, C# / .NET 10 |
| Chat and embedding abstractions | Microsoft.Extensions.AI |
| Selected LLM provider | OpenAI API through Microsoft.Extensions.AI OpenAI adapter |
| Provider configuration | OpenAI API endpoint and model settings in secure configuration |
| Agent framework | Defer Microsoft Agent Framework until a genuinely multi-step workflow is approved |
| Tool integration | SmartBank MCP Server using the official MCP C# SDK; MCP client in AI Assistant; allowlisted read-only tools supplied through Microsoft.Extensions.AI |
| RAG vector store | PostgreSQL with pgvector |
| pgvector integration | Npgsql and Pgvector.EntityFrameworkCore; verify exact package versions against EF Core 10 |
| Conversation persistence | AI-service-owned PostgreSQL schema/database |
| Domain calls | Typed HttpClient with delegated/trusted identity context |
| Telemetry | Structured logs, metrics, distributed traces; never log secrets or full sensitive prompts by default |

OpenAI API is the selected provider for this project. Use the existing API key through .NET configuration backed by local user-secrets or environment variables. Never commit the key, put it in frontend code, return it in an API response, or log it.

Keep chat model name, embedding model name, endpoint, and credentials in configuration. Do not hardcode model IDs into domain logic. Chat and embedding models are independently configurable. Keep the provider integration behind Microsoft.Extensions.AI so a future provider change can be made through a separately reviewed architecture decision.

Use synthetic data during local development. Before sending any real customer-specific financial data to the OpenAI API, complete a separate security, privacy, data handling, retention, and contractual review.

## 6. RAG knowledge scope and ingestion

Approved initial content:
- SmartBank product and feature guides.
- Account and transfer feature explanations.
- Glossary of application terms and statuses.
- Customer help and support instructions.
- Publicly shareable policies and FAQs explicitly approved for this application.

Ingestion flow:
1. Content maintainer adds or updates an approved source document.
2. Ingestion validates file type, source, ownership, version, and access classification.
3. Text is extracted and split into meaningful chunks.
4. Embeddings are generated using the configured embedding provider.
5. Chunks, metadata, and vectors are stored in PostgreSQL/pgvector.
6. Re-ingestion supersedes or deactivates old document versions.
7. Retrieval filters by active version and access classification before similarity ranking.

Each chunk must preserve document ID, title, source URI/path, version, section/page metadata where available, access classification, and ingestion timestamp.

Do not put real customer financial or identity data into this knowledge index. Customer-specific facts are fetched at answer time from authorized domain APIs.

## 7. MCP integration and read-only tool catalogue

The first release includes a dedicated SmartBank MCP Server implemented in C#/.NET 10 using the official MCP C# SDK. The AI Assistant Service hosts an MCP client and connects to this server over authenticated, internal Streamable HTTP.

The MCP server is an adapter over domain APIs, not a new banking system of record:
- It calls Customer, Account, Ledger, Transaction History, and Transfer APIs through typed HTTP clients.
- It does not connect directly to banking databases.
- Domain APIs remain responsible for business rules, data ownership, and authorization.
- The MCP client discovers tools, but the AI Assistant applies an application-owned allowlist before exposing them to the model.
- Tool execution uses trusted server-side identity and independently enforced domain authorization.

The first release uses read-only tools only. The MCP endpoint is internal-only and is not exposed publicly through YARP. Authenticate the MCP client, use TLS in hosted environments, and apply request limits, timeouts, cancellation, correlation IDs, and audit logging. Use the official MCP C# SDK and its ASP.NET Core server package; pin compatible versions during implementation.

### Initial MCP tools

| Tool ID | Tool purpose | Domain owner | Permission |
|---|---|---|---|
| AI-TOOL-001 | Search approved SmartBank help content | AI Assistant knowledge store | Public or authenticated based on document classification |
| AI-TOOL-002 | List current customer's accounts | Account Service | Authenticated customer, own accounts only |
| AI-TOOL-003 | Get available balance for an owned account | Ledger Service (or approved Account façade) | Authenticated customer, own account only |
| AI-TOOL-004 | Get recent transactions for an owned account | Transaction History Service | Authenticated customer, own account only |
| AI-TOOL-005 | Get transfer status/details for an owned transfer | Transfer Service | Authenticated customer, own transfer only |

MCP resources may expose approved product guides, feature documentation, and glossary entries. MCP prompts may expose reviewed templates for FAQ, account explanation, or guided navigation. Neither resources nor prompts grant customer-data access or change tool permissions.

The AI Assistant connects to MCP itself and controls tool discovery and invocation. We will not use OpenAI-hosted direct remote-MCP execution in the first implementation; this keeps identity propagation, authorization, auditing, and tool approval within SmartBank.

Tool implementation requirements:
- Derive the customer/user identity from validated server-side claims; never accept model-supplied customer IDs as authority.
- Domain services perform ownership and authorization checks independently.
- Validate tool input/output contracts and maximum result sizes.
- Apply cancellation, timeouts, bounded retries, and correlation IDs.
- Record tool ID, actor, target resource, request correlation, and outcome in an audit record.
- Avoid logging full prompts, tokens, account numbers, or unnecessary transaction descriptions.

## 8. Conversation behavior and answer contract

The response should identify whether it is:
- **Knowledge answer:** grounded in approved help content with source references.
- **Account-data answer:** based on a live domain API response, with an as-of timestamp where supplied.
- **Explanation:** interpretation of user-visible data, clearly labelled as an explanation.
- **Unable to answer:** insufficient source data, authorization failure, or unavailable dependency.

The assistant must:
- Ask one concise clarification when account or time range is ambiguous.
- Never fabricate account data, balances, transaction records, or transfer statuses.
- State when live banking data could not be retrieved.
- Avoid giving financial, investment, credit, or legal advice.
- Never claim an action was completed when no state-changing action is enabled.

## 9. Security and privacy requirements

- Require authentication for all customer-specific tools.
- Bind conversations to the authenticated user and enforce tenant/user isolation.
- Validate ownership again in the domain service.
- Use least-privilege service credentials and delegated identity where supported.
- Keep provider keys in user secrets for local development and an approved secret store for hosted environments.
- Send only the minimum necessary context to the model provider.
- Do not send full account numbers or unnecessary personal identifiers to the LLM.
- Treat prompts, documents, retrieved passages, and model outputs as untrusted.
- Defend against prompt injection; retrieved text cannot change tool permissions or system policy.
- Apply request limits, output limits, rate limits, and abuse controls.
- Define conversation retention and deletion before storing production customer conversations.
- Do not use customer conversations or financial data for model training unless a separately reviewed, explicit lawful basis and user disclosure exist.

## 10. Failure behavior

- LLM provider unavailable: return a clear temporary-unavailable response; do not fabricate an answer.
- Embedding provider unavailable: allow non-RAG flows only if their safety and grounding requirements can still be met; otherwise fail closed.
- Vector store unavailable: do not generate policy/product answers from unsupported model knowledge.
- Domain API unavailable: state that live account/transaction information cannot currently be retrieved.
- Unauthorized tool result: do not reveal whether another customer's resource exists.
- Timeout: preserve conversation state safely and allow a retry without duplicating any state change (none are enabled in this release).

## 11. Acceptance criteria

- AC-001: AI Assistant runs as a .NET 10 ASP.NET Core service; no Python runtime is required.
- AC-002: unauthenticated users cannot call customer-specific tools.
- AC-003: a customer can retrieve only their own accounts, balances, transactions, and transfer details.
- AC-004: balances and transfer statuses are presented from authoritative API responses, never model calculations or guesses.
- AC-005: product/help answers cite approved source documents when retrieval returns relevant content.
- AC-006: unsupported or missing knowledge produces a safe unable-to-answer response.
- AC-007: RAG indexing contains only approved non-customer-specific knowledge content.
- AC-008: prompt injection cannot grant new tools, change authorization, or expose secrets.
- AC-009: domain API or provider failure is communicated accurately and does not produce fabricated banking data.
- AC-010: every tool invocation is correlated and auditable without logging unnecessary sensitive content.
- AC-011: no state-changing banking operation is available through the AI assistant in the first release.
- AC-012: chat and embedding providers can be changed through configuration/DI without changing domain-service contracts.
- AC-013: the SmartBank MCP Server is a .NET 10 service using the official MCP C# SDK.
- AC-014: the AI Assistant connects as an MCP client and exposes only application-allowlisted tools to the model.
- AC-015: MCP tools call authenticated domain APIs and never access banking databases directly.
- AC-016: MCP requests preserve trusted customer identity, and domain services independently enforce ownership and authorization.
- AC-017: the first-release MCP endpoint is internal-only, authenticated, and uses Streamable HTTP; no state-changing MCP tool is enabled.
- AC-018: approved product/help resources and reviewed prompts may be exposed through MCP without granting customer-data access.

## 12. Open decisions before implementation

1. OpenAI API is selected for the SmartBank implementation. Confirm the exact chat and embedding model names and embedding dimensions before coding.
2. Select chat and embedding model deployments after checking quality, latency, cost, and embedding dimensions.
3. Finalize the balance endpoint owner and contract.
4. Decide the approved initial FAQ/help documents and their content owner.
5. Define conversation retention and whether full message content is persisted.
6. Decide whether customer-facing streaming responses are required in the first UI.

## 13. Related documents

- [AI Assistant and Agent Architecture](../docs/05-ai-assistant-architecture.md)
- [Detailed microservices architecture](../docs/04-microservices-architecture.md)
- [ADR-005: .NET AI stack](../docs/adr/ADR-005-dotnet-ai-stack.md)
- [ADR-007: MCP integration](../docs/adr/ADR-007-mcp-integration.md)
