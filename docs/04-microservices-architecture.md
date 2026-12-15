# SmartBank Detailed Microservices Architecture

**Status:** Draft for review  
**Scope:** Initial end-to-end mini-banking release  
**Technology baseline:** .NET 10, ASP.NET Core Web API, YARP, Apache Kafka, PostgreSQL, EF Core, Docker Compose, GitHub Actions

## 1. Architecture goals

SmartBank is a realistic, functional mini-banking application. The architecture must support complete customer and account journeys, internal money transfers, reliable ledger posting, transaction history, and notifications.

The design prioritizes clear business capability ownership, independently deployable services, a single authoritative ledger, idempotent commands, explicit transfer states, recoverable failure handling, and repeatable local deployment.

The initial release uses synthetic data and local infrastructure. It is not connected to real payment rails, real customer funds, or a regulated banking environment.

## 2. Proposed service landscape

The initial design uses eight business services, including the AI Assistant Service. These are capability boundaries, not a requirement to create a service for every table or endpoint.

| Service | Owns | Main responsibilities |
|---|---|---|
| Identity Service | Users, credentials, roles, session/refresh-token records | Authentication, token issuance, identity and access |
| Customer Service | Customer profiles and onboarding status | Create and maintain customer profiles; publish lifecycle events |
| Account Service | Account records, status, product/type, ownership links | Open and maintain accounts; validate status and ownership |
| Transfer Service | Transfer requests, idempotency records, transfer lifecycle | Accept transfer commands, coordinate validation and ledger posting, expose status |
| Ledger Service | Ledger accounts, journal transactions, entries and holds if needed | Enforce financial invariants, post balanced entries, provide authoritative balances |
| Transaction History Service | Read-optimized transaction projections | Consume events and provide paginated transaction history |
| Notification Service | Notification requests, delivery attempts and outcomes | Consume events and deliver notifications through replaceable adapters |
| AI Assistant Service | Conversation/session metadata, agent workflow state, tool-call audit metadata, retrieval metadata | .NET 10 chat API, LLM integration, RAG, agent orchestration, and controlled domain API tools; never own banking records |

### 2.1 Identity Service
- Authenticates users and issues access tokens.
- Supports roles and claims needed by customer and operational use cases.
- Does not own customer profile or account data.
- Other services validate tokens and enforce resource-level authorization.

### 2.2 Customer Service
- Creates and updates customer profiles.
- Maintains onboarding/profile lifecycle state.
- Publishes events such as CustomerCreated and CustomerProfileUpdated.
- Does not create accounts by directly writing to the Account Service database.

### 2.3 Account Service
- Opens accounts for eligible customers.
- Maintains account reference, product type, currency, status, and customer ownership.
- Answers whether an account exists, is active, and is eligible for an operation.
- Does not calculate or independently own the authoritative posted balance.
- May later maintain a read projection for display, but it must be identified as a projection and reconciled against Ledger Service data.

### 2.4 Transfer Service
- Accepts transfer requests and assigns a stable transfer ID.
- Enforces request-level idempotency.
- Validates transfer intent and coordinates account checks and ledger posting.
- Maintains explicit lifecycle states: Pending, Processing, Completed, Failed, and Reversed where applicable.
- Recovers safely from timeouts by retrying with the same ledger operation ID or querying the ledger outcome.
- Publishes transfer lifecycle events through an outbox.

### 2.5 Ledger Service
- Is the sole authority for posted financial entries and authoritative balances.
- Stores journal transactions and their debit/credit entries.
- Ensures every posted journal transaction balances: total debits equal total credits for the transaction currency.
- Enforces available-funds checks and concurrent debit protection inside its own database transaction.
- Supports idempotent posting commands.
- Uses reversals or adjustment entries rather than silently editing or deleting posted financial history.
- Exposes balance and ledger inquiry APIs.

### 2.6 Transaction History Service
- Builds query-friendly transaction views from events.
- Supports pagination, filtering, and transaction detail queries.
- Is eventually consistent with the Ledger Service.
- Is not the source of truth for balances or postings; a delayed projection must not change financial correctness.

### 2.7 Notification Service
- Consumes customer, account, and transfer events.
- Creates notification records and tracks delivery attempts.
- Uses bounded retries and a dead-letter path for repeated failures.
- Must not block or roll back a successful ledger posting because a notification provider is unavailable.

### 2.8 AI Assistant Service
- Runs as an independently deployable ASP.NET Core Web API using C# and .NET 10; no Python service/runtime is part of the architecture.
- Uses Microsoft.Extensions.AI for provider-neutral chat and embedding integration.
- Uses Microsoft Agent Framework for .NET when multi-step agent orchestration and controlled tool use are required.
- Uses PostgreSQL with pgvector for approved knowledge retrieval; customer-specific financial data is fetched through authorized domain APIs, not indexed into shared RAG content.
- Calls banking capabilities only through authenticated, allowlisted domain APIs.
- Has no direct access to banking databases and cannot post to Ledger Service.
- Any future transfer initiation requires a separate authenticated confirmation bound to exact transfer details and then uses Transfer Service.
- See [AI Assistant and Agent Architecture](05-ai-assistant-architecture.md) for the detailed design and safeguards.

## 3. Logical topology

    Web / Mobile Client
            |
            v
       YARP API Gateway
            |
            +------ Identity Service
            +------ Customer Service
            +------ Account Service
            +------ Transfer Service --------+
            +------ Ledger Service           |
            +------ Transaction History      |
            +------ Notification (internal)  |
            +------ AI Assistant (.NET 10)  |
                                             |
                                      Apache Kafka
                               (business events / projections)
                                             |
                 +---------------------------+--------------------+
                 |                           |                    |
          Transaction History          Notification          Other consumers

Each business service owns its own PostgreSQL database/schema boundary. No service reads or writes another service's tables directly.

This is a logical view. Physical deployment topology, topic partition counts, replicas, and scaling policies will be decided as implementation and workload requirements become clearer.

## 4. Data ownership and consistency

- Each service owns its persistence model and migrations.
- Cross-service data access happens through documented APIs or published events.
- No shared database tables and no cross-service SQL joins.
- Ledger Service is authoritative for posted balances and journal entries.
- Account Service owns account status and metadata, not the financial ledger.
- Transaction History is an eventually consistent read model.
- Events are facts that have already occurred; commands request work and must be validated by the owning service.
- A service must not publish an event before its corresponding database transaction commits.

Use the transactional outbox pattern for reliable event publication. Consumers must be idempotent because Kafka delivery and application retries can result in duplicate processing.

## 5. Communication rules

### Synchronous HTTP

Use HTTP when the caller needs an immediate answer:
- Gateway to a business service.
- Transfer Service to Account Service for account eligibility checks.
- Transfer Service to Ledger Service to request a posting and receive a definitive result or operation reference.
- Clients querying customer, account, transfer, balance, or transaction-history resources.

Keep internal APIs versioned and documented. Apply timeouts, correlation IDs, authentication, and bounded retries only where retry semantics are safe.

### Asynchronous Kafka

Use Kafka for events and downstream work that does not need to complete inside the original HTTP request:
- Customer lifecycle events.
- Account lifecycle events.
- Transfer lifecycle events.
- Ledger posting events.
- Transaction-history projection updates.
- Notification requests.
- Selected AI-related domain events only where an approved use case requires them; AI tool calls still use authenticated domain APIs.
- Selected AI-related domain events only where an approved use case requires them; AI tool calls still use authenticated domain APIs.

Initial topic candidates:
- customer.events.v1
- account.events.v1
- transfer.events.v1
- ledger.events.v1
- notification.requests.v1

Event names and schemas are provisional. Before implementation, define versioned event contracts containing event ID, event type, schema version, occurred-at timestamp, correlation ID, causation ID, and aggregate/business identifier.

Kafka is not a substitute for a database transaction or a synchronous request/response mechanism for every operation.

## 6. Internal money-transfer workflow

The first release supports transfers between eligible SmartBank accounts in the same supported currency. External payment rails, FX, fees, scheduled transfers, and cross-border payments are outside the initial workflow unless separately specified.

### 6.1 Request

The client submits source account, destination account, amount, currency, and a client-provided idempotency key through the Gateway.

Transfer Service validates the request and idempotency key, creates or retrieves the transfer record, and returns a stable transfer ID and current status.

### 6.2 Orchestration

1. Transfer Service verifies that source and destination accounts exist and are eligible through Account Service.
2. Transfer Service sends a posting command to Ledger Service using a stable operation ID derived from the transfer.
3. Ledger Service performs all financial checks and posting within its own transaction. It verifies currency compatibility, ledger-account eligibility, available funds, and duplicate operation ID.
4. For an accepted transfer, Ledger Service writes a balanced journal transaction with debit and credit entries atomically. Both entries commit together.
5. Ledger Service records an outbox event in the same database transaction.
6. Transfer Service records the definitive result and transitions the transfer to Completed or a defined failure state.
7. Ledger and transfer events are published to Kafka. Transaction History and Notification consume them independently.

### 6.3 Critical correctness rules

- Ledger Service, not Transfer Service, performs the authoritative available-funds check.
- Debit and credit entries for one internal transfer must commit atomically in Ledger Service.
- A repeated request with the same idempotency key must not create a second transfer.
- A repeated ledger posting command with the same operation ID must return the original outcome rather than post again.
- Concurrent transfers from one source account must not overspend it. Ledger Service must use appropriate database locking/isolation and enforce the invariant transactionally.
- If a network timeout occurs after Ledger Service may have committed, Transfer Service must query or retry using the same operation ID. It must never invent a new posting ID to try again.
- A successful ledger posting must not be rolled back because a history projection or notification delivery fails.
- Corrections to a posted transfer use a separately authorized reversal/adjustment workflow with linked audit references.

### 6.4 Transfer state model

| State | Meaning |
|---|---|
| Pending | Request accepted and recorded; processing has not completed |
| Processing | Account checks and/or ledger operation are in progress |
| Completed | Ledger confirms the balanced posting |
| Failed | A definitive business or processing failure is recorded |
| Reversed | A previously completed transfer has a separately recorded reversal |

A timeout alone is not proof of failure. Where the ledger outcome is unknown, the transfer remains recoverable/in-progress until the outcome is resolved.

## 7. API boundary candidates

These are initial resource candidates, not final OpenAPI contracts.

| Service | Candidate endpoints |
|---|---|
| Identity | POST /api/v1/auth/login; POST /api/v1/auth/refresh |
| Customer | POST /api/v1/customers; GET /api/v1/customers/{customerId}; PATCH /api/v1/customers/{customerId} |
| Account | POST /api/v1/accounts; GET /api/v1/accounts/{accountId}; GET /api/v1/customers/{customerId}/accounts |
| Transfer | POST /api/v1/transfers; GET /api/v1/transfers/{transferId} |
| Ledger | GET /api/v1/accounts/{accountId}/balance; GET /api/v1/ledger/transactions/{journalId} |
| Transaction History | GET /api/v1/accounts/{accountId}/transactions |

The Gateway routes external client traffic to the relevant service. Internal service endpoints should not automatically be exposed publicly.

## 8. Security, audit, and observability

- Require authenticated access for customer and banking operations.
- Enforce authorization in each service, not only at the Gateway.
- Validate ownership: a customer must not query or operate on another customer's account.
- Never log passwords, access tokens, secrets, or unnecessary sensitive customer data.
- Use managed configuration/secrets for non-local environments; local secrets must not be committed.
- Record auditable actor, action, target, timestamp, correlation ID, and outcome for sensitive operations.
- Propagate correlation and trace context across HTTP and Kafka.
- Capture structured logs, metrics, distributed traces, health/readiness endpoints, and consumer lag.
- Include operational visibility for failed transfers, outbox backlog, retries, and dead-letter messages.

## 9. Reliability patterns

Initial implementation should include:
- Transactional outbox for database-to-Kafka publication.
- Idempotent Kafka consumers and command handlers.
- Bounded retries with backoff and dead-letter handling.
- HTTP timeouts and carefully selected retry policies.
- Health and readiness checks.
- Correlation IDs and structured logs.
- Reconciliation checks between ledger postings, transfer states, and history projections.

A circuit breaker may be added where repeated downstream failures could otherwise exhaust resources. Do not apply retries indiscriminately to non-idempotent operations.

## 10. Initial delivery boundaries

To keep the first end-to-end release achievable, implement in this order:

1. Platform foundation: shared conventions, service hosting, health checks, Docker Compose, configuration, and Gateway.
2. Identity and Customer: authentication baseline and customer profile lifecycle.
3. Account: account opening, status, and ownership validation.
4. Ledger: journal model, balanced posting, available-funds enforcement, and idempotency.
5. Transfer: internal transfer orchestration and recoverable state transitions.
6. Kafka integration: outbox publishing, event contracts, history projection, and notifications.
7. Hardening: authorization tests, concurrency tests, failure/retry tests, observability, CI, and operational documentation.

The first vertical slice should demonstrate: create customer → open two accounts → fund an account through a controlled opening-balance/seed operation → transfer funds → verify ledger entries and balance → view transaction history.

The seed/funding mechanism is for local test setup only and must be explicitly restricted from normal customer-facing use.

## 11. Decisions requiring review before implementation

1. Confirm the eight-service target boundary, including the AI Assistant Service, and decide which capabilities are deferred from the first release.
2. Confirm the first-release account currencies and whether transfers are same-currency only.
3. Confirm the initial authentication approach and whether a dedicated Identity Service is required in the first vertical slice.
4. Confirm whether the first release needs an operational/admin interface or API-only operations.
5. Set measurable non-functional targets after defining the local development and expected demonstration workload.
6. Review AI-specific decisions in [05-ai-assistant-architecture.md](05-ai-assistant-architecture.md), including provider, .NET orchestration, retrieval, privacy, and action-confirmation scope.
6. Review the AI-specific decisions in [05-ai-assistant-architecture.md](05-ai-assistant-architecture.md), including provider, orchestration, retrieval, privacy, and action-confirmation scope.

## 12. Acceptance criteria for this architecture

- Every business service has a documented responsibility and owns its data.
- No service accesses another service's database directly.
- Ledger is the sole authority for posted balances and financial entries.
- A transfer creates a balanced debit/credit journal transaction atomically.
- Repeated client requests and repeated ledger commands do not duplicate money movement.
- Concurrent debit attempts cannot cause the source account to exceed its available funds.
- Transfer state can recover from a timeout where the ledger outcome is initially unknown.
- Kafka consumers tolerate duplicate events.
- History and notification failures do not invalidate a committed ledger posting.
- The first vertical slice can be run locally using documented commands and synthetic data.
- AI Assistant is implemented in .NET 10 and has no direct access to banking databases.
- AI can invoke only allowlisted, authenticated domain APIs; state-changing actions remain disabled until a separately reviewed confirmation workflow is implemented.
- AI Assistant has no direct access to banking databases and can invoke only allowlisted, authenticated domain APIs.
- AI-assisted state-changing actions remain disabled until a separately reviewed confirmation workflow is implemented.

## 13. Related documents

- [Project overview](01-project-overview.md)
- [System requirements](02-learning-requirements.md)
- [Initial architecture](03-initial-architecture.md)
- [AI Assistant and Agent Architecture](05-ai-assistant-architecture.md)
- [AI Assistant and Agent Architecture](05-ai-assistant-architecture.md)
- [Architecture Decision Records](adr/README.md)
- [Implementation roadmap](../plans/implementation-roadmap.md)
