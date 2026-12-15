# Initial System Architecture

- **Status:** Draft
- **Parent:** [Project overview](01-project-overview.md)

## 1. Architecture intent

SmartBank will be implemented as a cohesive banking application using independently runnable and deployable ASP.NET Core microservices. The architecture must support real business workflows, reliable financial state changes, explicit data ownership, and independently scalable components.

The implementation will be incremental. Start with a small number of services to establish independent execution and communication, then introduce the gateway, Kafka, persistence, and banking workflows through reviewed specifications.

## 2. Conceptual topology

```mermaid
flowchart TB
    Client[Web / Mobile Client]
    Gateway[API Gateway - YARP]
    Identity[Identity and Access]
    Customer[Customer Capability]
    Account[Account Capability]
    Transfer[Transfer Orchestration]
    Ledger[Ledger and Posting]
    History[Transaction History]
    Notification[Notification]

    Kafka[Apache Kafka]

    Client -->|HTTPS| Gateway
    Gateway --> Identity
    Gateway --> Customer
    Gateway --> Account
    Gateway --> Transfer

    Transfer -->|Synchronous query / command where needed| Account
    Transfer -->|Initiate posting workflow| Ledger
    Transfer -->|Publish business events| Kafka
    Ledger -->|Publish posting outcome| Kafka
    Kafka --> History
    Kafka --> Notification
    Kafka --> Account

    Customer --- CustomerDB[(Customer PostgreSQL)]
    Account --- AccountDB[(Account PostgreSQL)]
    Transfer --- TransferDB[(Transfer PostgreSQL)]
    Ledger --- LedgerDB[(Ledger PostgreSQL)]
    History --- HistoryDB[(History PostgreSQL)]
    Identity --- IdentityDB[(Identity PostgreSQL)]
    Notification --- NotificationDB[(Notification PostgreSQL)]
```

This is a conceptual capability topology, not a final service decomposition or finalized sequence diagram. The service boundaries and exact call/event contracts must be reviewed against business ownership and consistency requirements before implementation.

## 3. Service and data ownership

- Each service owns its business capability, data model, persistence, and migrations.
- No service directly queries another service's database.
- Cross-service information is obtained through documented APIs or versioned integration events.
- A service may maintain a local projection of data received through events when the use case requires it.
- Shared contracts must not become a shared database or tightly coupled shared domain model.
- Service boundaries must be justified by business ownership, change autonomy, consistency, and operational needs.

## 4. Communication choices

### Synchronous HTTP

Use HTTP when the caller requires an immediate response, such as an inquiry or a validation needed to continue a customer interaction.

Design considerations:
- Explicit, versioned API contracts.
- Timeouts, cancellation, and bounded retries where safe.
- Clear error responses and downstream failure handling.
- Avoid long synchronous call chains in critical money movement.
- Do not retry non-idempotent commands without an idempotency strategy.

### Asynchronous Kafka events

Use Kafka when a service publishes a business fact or initiates an asynchronous workflow without waiting for every consumer to finish.

Design considerations:
- Events describe facts that have occurred; commands request work.
- Define event names, versions, keys, and payload contracts.
- Consumers must tolerate duplicate delivery.
- Partition keys and ordering requirements must be deliberate.
- Offset commits must be coordinated with processing and persistence.
- Retry and dead-letter behavior must be observable.
- Use an Outbox pattern where a database state change and event publication must be made reliable together.

Kafka is not a replacement for every HTTP call. Select the interaction style based on response needs, consistency, coupling, and failure behavior.

## 5. Financial correctness and ledger direction

Money movement must be modeled as an auditable financial workflow, not as an uncoordinated update to two balance columns.

The design must specify:
- A ledger model with balanced debit and credit postings.
- Transfer lifecycle and allowed state transitions.
- Idempotency keys and duplicate request handling.
- Concurrency control and available-funds validation.
- Reservation, posting, reversal, and compensation semantics.
- Reliable publication of posting and transfer events.
- Reconciliation and operational handling of stuck or inconsistent workflows.

A posted financial record must be immutable in normal operation. Corrections should be represented by auditable reversal or adjustment entries. The exact ledger and transfer ownership boundaries remain an open design decision.

## 6. API Gateway direction

YARP is the planned gateway technology. It will own external routing and selected cross-cutting policies. Banking business rules and authoritative authorization decisions remain in the appropriate services or identity capability.

The gateway specification must define routes, forwarded headers, correlation identifiers, authentication responsibilities, timeouts, error behavior, health checks, and explicit non-responsibilities.

## 7. Kafka direction

Apache Kafka is the selected messaging platform. RabbitMQ is not in the planned stack.

The Kafka specification must define:
- Broker and local development topology.
- Topic naming, ownership, retention, and partition strategy.
- Partition keys and per-entity ordering needs.
- Producer acknowledgement and delivery configuration.
- Consumer group identity, scaling, and rebalancing behavior.
- Serialization and schema evolution.
- Offset commit policy.
- Retry, backoff, and dead-letter strategy.
- Duplicate handling and idempotent business processing.
- Outbox/Inbox strategy where required.
- Monitoring and operational recovery.

## 8. Persistence direction

PostgreSQL is the selected relational database. Each service owns its database and migration lifecycle. A single local PostgreSQL server may host separate databases during development, but service boundaries and credentials must preserve ownership.

## 9. Security and audit

The design must address identity lifecycle, authentication, authorization, service-to-service trust, least-privilege database and Kafka access, secret management, encryption in transit, sensitive-data minimization, and audit trails.

Never log credentials, tokens, or sensitive customer information. Use synthetic data in local development.

## 10. Reliability and operations

The architecture will progressively define and implement:
- Timeouts, cancellation, bounded retries, and circuit breakers where appropriate.
- Idempotent commands and consumers.
- Outbox/Inbox and recoverable event processing.
- Health and readiness checks.
- Structured logs, metrics, correlation IDs, and distributed traces.
- Graceful shutdown and Kafka consumer lifecycle.
- Backup, restore, replay, reconciliation, and recovery procedures.

## 11. Delivery sequence

1. Finalize product scope and initial service responsibilities.
2. Specify and create the initial independent .NET services.
3. Implement and test synchronous HTTP communication.
4. Introduce YARP and validate gateway routing.
5. Specify and implement Kafka event contracts and producer/consumer flows.
6. Add service-owned PostgreSQL persistence.
7. Implement a fully specified banking workflow with ledger invariants and idempotency.
8. Add security, audit, resilience, observability, containers, and CI/CD.

Each increment requires a reviewed specification and acceptance criteria before code is written.
