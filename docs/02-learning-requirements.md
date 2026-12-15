# SmartBank System Requirements

- **Status:** Draft
- **Parent:** [Project overview](01-project-overview.md)

This document establishes the initial system-level requirements for the SmartBank mini-banking application. Detailed business and feature specifications will refine these requirements before implementation.

## 1. Functional requirements

| ID | Requirement | Expected system behavior |
|---|---|---|
| REQ-001 | Customer onboarding | Register and maintain customer profiles with validation and defined lifecycle states. |
| REQ-002 | Identity and access | Authenticate users and authorize access to permitted customer and banking operations. |
| REQ-003 | Account management | Open, view, and manage eligible bank accounts according to defined account rules. |
| REQ-004 | Balance inquiry | Return accurate account and available-funds information. |
| REQ-005 | Money transfer | Initiate and track transfers between eligible accounts with explicit state transitions. |
| REQ-006 | Ledger posting | Record balanced debit and credit postings for completed financial movements. |
| REQ-007 | Transaction history | Provide a consistent, traceable view of account transaction activity. |
| REQ-008 | Notifications | Generate and track customer notifications for specified business events. |
| REQ-009 | Auditability | Record relevant security and business actions with traceable identifiers. |
| REQ-010 | Service independence | Run and deploy services independently with explicit contracts and ownership. |
| REQ-011 | Synchronous integration | Support documented HTTP interactions where an immediate response is required. |
| REQ-012 | Asynchronous integration | Publish and consume versioned business events using Apache Kafka. |
| REQ-013 | Data ownership | Persist data within the owning service; prohibit direct cross-service database access. |
| REQ-014 | Operational visibility | Expose health information and produce correlated logs, metrics, and traces. |
| REQ-015 | Automated quality | Validate business rules, contracts, critical journeys, and failure behavior through automated tests. |

## 2. Financial correctness requirements

- **FIN-001:** A posted ledger transaction must have balanced debit and credit entries.
- **FIN-002:** A transfer must not be posted more than once when the same client request is retried.
- **FIN-003:** A transfer must follow documented states and permitted transitions.
- **FIN-004:** Failure during a multi-step transfer must lead to a defined retry, pending, reversal, or compensation outcome; it must never silently leave an untraceable partial movement.
- **FIN-005:** Available funds and account status must be validated according to the approved business rules.
- **FIN-006:** Every financial movement must be traceable through stable transaction, transfer, and correlation identifiers.
- **FIN-007:** Financial records must not be silently overwritten or deleted; corrections must follow an auditable adjustment or reversal process.

## 3. Non-functional requirements

- **Security:** authentication, authorization, least privilege, secure secrets, and protection of sensitive data.
- **Correctness:** transactional integrity within service boundaries and explicit distributed consistency behavior.
- **Reliability:** bounded retries, idempotent processing, recovery from transient failures, and observable failed messages.
- **Availability:** service dependencies and degraded behavior must be documented.
- **Performance:** response-time and throughput targets will be set after workload assumptions are defined.
- **Scalability:** services and Kafka consumers should be scalable according to workload and partitioning constraints.
- **Auditability:** important customer, security, and financial operations must be traceable.
- **Maintainability:** service responsibilities and contracts must be documented and independently testable.
- **Observability:** structured logs, metrics, health checks, and distributed traces.
- **Recoverability:** backup, restore, replay, reconciliation, and recovery procedures must be designed for persisted and event-driven workflows.

## 4. Initial acceptance criteria

### Service platform

- **AC-001:** Each initial service builds and starts independently.
- **AC-002:** Each service exposes documented liveness and readiness behavior.
- **AC-003:** Service configuration and endpoints are independently configurable.

### Service communication

- **AC-004:** A documented HTTP request can be made from one service to another.
- **AC-005:** The caller handles timeout, cancellation, unavailable destination, and non-success responses.
- **AC-006:** API Gateway routes requests to the correct service without owning business rules.

### Kafka integration

- **AC-007:** A producer publishes an event matching a versioned event contract.
- **AC-008:** The intended consumer group receives and processes the event.
- **AC-009:** Duplicate delivery does not cause duplicate business effects.
- **AC-010:** Offset handling, retry, and dead-letter behavior are documented and tested.

### Data and financial integrity

- **AC-011:** Services access only their own persisted data.
- **AC-012:** A successful ledger posting contains balanced debit and credit entries.
- **AC-013:** Repeating a transfer request with the same idempotency key does not create another posting.
- **AC-014:** A failed or interrupted transfer has a visible, recoverable state.
- **AC-015:** A transaction can be traced across the relevant services using stable identifiers.

## 5. Constraints and assumptions

- Target runtime: .NET 10, subject to SDK and package compatibility checks.
- Database: PostgreSQL, with service-owned databases or equivalent isolated ownership.
- Messaging: Apache Kafka; RabbitMQ is not selected.
- Local infrastructure will use containers where appropriate.
- The initial environment uses synthetic data and does not process real funds.
- The product scope and business rules will be refined in dedicated feature specifications.

## 6. Open business decisions

The following must be agreed before implementing affected features:

1. Customer types and onboarding requirements.
2. Supported account types, currencies, and account lifecycle.
3. Transfer types, limits, fees, and eligibility rules.
4. Available-balance and reservation semantics.
5. Ledger account model and posting rules.
6. Transfer failure, reversal, and reconciliation behavior.
7. Authentication factors, roles, and authorization policies.
8. Audit retention and notification delivery expectations.
