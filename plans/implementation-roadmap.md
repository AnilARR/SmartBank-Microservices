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
- Build a separately deployable C#/.NET 10 ASP.NET Core AI Assistant Service.
- Add Microsoft.Extensions.AI, a provider adapter, and safe model configuration.
- Implement RAG over approved product/help content using PostgreSQL and pgvector, with .NET ingestion and vector abstractions evaluated for compatibility.
- Add authenticated, read-only tools for account, balance, transaction, and transfer-status queries.
- Add Microsoft Agent Framework for .NET workflows only after tool contracts and state handling are specified.
- Evaluate grounding, hallucination, prompt injection, data isolation, and tool authorization.
- Keep money movement disabled in the initial AI release; a later increment may add a separately approved confirmation-bound Transfer Service command.

## Increment 9 — Production engineering and delivery

- Complete authentication, authorization, service security, and audit controls.
- Add structured logging, metrics, distributed tracing, and operational dashboards.
- Add Dockerfiles and Docker Compose for reproducible local environments.
- Add GitHub Actions build, test, and quality gates.
- Document deployment, configuration, backup/restore, recovery, and reconciliation.

## Completion definition

An increment is complete when its approved acceptance criteria pass, relevant automated tests pass, documentation is current, and known limitations are recorded. Critical financial workflows require explicit evidence for correctness, idempotency, concurrency, and recovery.
