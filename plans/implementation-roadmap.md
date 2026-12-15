# SmartBank Product Implementation Roadmap

- **Status:** Proposed
- **Rule:** Each increment requires a reviewed product/technical specification and acceptance criteria before coding.

## Increment 0 — Product and SDD foundation

- Confirm product scope, actors, customer journeys, and business rules.
- Establish repository instructions and documentation structure.
- Define initial service boundaries and architecture decisions.
- Resolve open questions for the first end-to-end capability.

## Increment 1 — Service platform foundation

- Create the .NET solution and independently deployable ASP.NET Core services.
- Configure separate ports, health/readiness endpoints, and service-specific settings.
- Establish shared operational conventions without coupling business domains.
- Build, run, and test each service independently.

## Increment 2 — Synchronous service communication and gateway

- Specify API contracts and service dependencies.
- Configure HttpClient through dependency injection, timeouts, and cancellation.
- Handle unsuccessful responses and service unavailability.
- Introduce YARP and validate external routing and gateway responsibilities.

## Increment 3 — Kafka event-driven integration

- Specify business event contracts and topic ownership.
- Start Kafka locally and configure producers and consumers.
- Demonstrate partition keys, consumer groups, offsets, and duplicate delivery.
- Implement observable retry and dead-letter handling.
- Introduce Outbox/Inbox where the business workflow requires reliable state/event coordination.

## Increment 4 — PostgreSQL persistence and data ownership

- Define service-owned data models and database boundaries.
- Add PostgreSQL persistence and migrations.
- Implement repository/data access patterns appropriate to each service.
- Add integration tests and verify that no service accesses another service's database.

## Increment 5 — Customer and account capabilities

- Specify customer onboarding and lifecycle.
- Specify account opening, account status, and balance inquiry.
- Implement authorization and ownership checks.
- Validate business rules and audit behavior.

## Increment 6 — Ledger and money movement

- Specify ledger accounts, journal entries, debit/credit rules, and posting invariants.
- Specify transfer lifecycle, limits, available-funds rules, and concurrency behavior.
- Implement idempotent transfer initiation and reliable posting workflow.
- Handle reservations, failures, reversals/compensation, and stuck workflows.
- Validate with integration and end-to-end tests, including retries and concurrent requests.

## Increment 7 — Transaction history and notifications

- Build event-driven transaction history projections.
- Implement notification generation and delivery tracking.
- Handle duplicate events, retries, and poison messages.
- Verify traceability from transfer to ledger posting, history, and notification.

## Increment 8 — AI Banking Assistant

- Specify assistant use cases, user context, privacy, and conversation retention.
- Build a separately deployable C#/.NET 10 ASP.NET Core AI Assistant API after the core banking APIs are available.
- Build a dedicated SmartBank MCP Server using the official MCP C# SDK and ASP.NET Core Streamable HTTP transport.
- Add an MCP client to the AI Assistant; discover and expose only application-allowlisted read-only MCP tools through Microsoft.Extensions.AI.
- Keep the MCP endpoint internal-only, authenticated, and backed by existing domain APIs; never access service databases directly.
- Integrate the selected OpenAI API provider through Microsoft.Extensions.AI, using the project's existing API key from secure configuration.
- Keep the OpenAI key exclusively on the server; never expose it in client code or commit it to Git.

- Implement RAG over approved product/help content using PostgreSQL/pgvector with pgvector-dotnet and Npgsql/EF Core; keep customer-specific data out of the general knowledge index.
- Implement the six read-only use cases in specifications/service-specifications/ai-assistant-first-release.md: FAQ, account overview, balance inquiry, transaction lookup/explanation, transfer status, and guided navigation.
- Use MCP tools for account, balance, transaction, transfer-status, and approved knowledge operations; use MCP resources/prompts only for approved knowledge and reviewed templates.
- Start with Microsoft.Extensions.AI function calling and deterministic .NET application code; introduce Microsoft Agent Framework for .NET only for later multi-step workflows requiring checkpoints or human approval.
- Evaluate grounding, hallucination, prompt injection, data isolation, and tool authorization.
- Keep money movement disabled in the initial AI release; a later increment may add a separately approved confirmation-bound Transfer Service command.

## Increment 9 — Production engineering and delivery

- Complete authentication, authorization, service security, and audit controls.
- Add structured logging, metrics, distributed tracing, and operational dashboards.
- Add Dockerfiles and Docker Compose for reproducible local environments.
- Add GitHub Actions build, test, and quality gates.
- Document deployment, configuration, backup/restore, recovery, and reconciliation.

## Implementation sequencing note

Build and validate the core banking APIs as independently deployable .NET microservices first. The AI Assistant is also a .NET API/microservice, but it depends on those banking APIs for authenticated account, balance, transaction, and transfer-status tools. Build its first FAQ/RAG slice with synthetic data, then integrate read-only banking tools as their domain APIs become available. The AI Assistant calls the OpenAI API for language understanding/generation and uses its MCP client to call the SmartBank MCP Server. The MCP Server calls existing banking APIs; OpenAI and MCP do not replace SmartBank APIs or access their databases.

## Completion definition

An increment is complete when its approved acceptance criteria pass, relevant automated tests pass, documentation is current, and known limitations are recorded. Critical financial workflows require explicit evidence for correctness, idempotency, concurrency, and recovery.
