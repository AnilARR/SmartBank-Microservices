# Initial Architecture Direction

- **Status:** Draft
- **Parent:** [Project overview](01-project-overview.md)

## 1. Architecture intent

The system will use independently runnable and deployable ASP.NET Core services. It will demonstrate both synchronous request/response communication and asynchronous event-driven communication.

The first increment will remain deliberately small: two services and direct HTTP communication. Kafka and the gateway will be introduced in later increments after the base service-to-service interaction is understood.

## 2. Conceptual topology

```mermaid
flowchart TB
    Client[API Client / Postman]
    Gateway[API Gateway - YARP]
    ServiceA[Service A - ASP.NET Core]
    ServiceB[Service B - ASP.NET Core]
    Kafka[Apache Kafka]
    DB_A[(Service A PostgreSQL)]
    DB_B[(Service B PostgreSQL)]

    Client -->|HTTPS| Gateway
    Gateway -->|HTTP route| ServiceA
    Gateway -->|HTTP route| ServiceB
    ServiceA -->|Synchronous HTTP| ServiceB
    ServiceA -->|Publish event| Kafka
    Kafka -->|Consume event| ServiceB
    ServiceA --> DB_A
    ServiceB --> DB_B
```

This is a target learning topology, not the first implementation increment. The gateway, Kafka, and PostgreSQL will be added incrementally and may be deployed separately from the business services.

## 3. Communication choices

### Synchronous HTTP

Use HTTP when the caller requires an immediate response to continue the current interaction. Examples include retrieving data or asking another service to validate a request.

Design considerations:
- Use explicit API contracts.
- Configure timeouts and cancellation.
- Avoid unbounded retry loops.
- Handle non-success responses and unavailable dependencies.
- Avoid creating long chains of synchronous service calls.

### Asynchronous Kafka events

Use Kafka when a producer needs to publish a fact or work item without waiting for every interested consumer to finish.

Design considerations:
- Events describe something that happened; commands request an action.
- Define event names, versions, keys, and payload contracts.
- Consumers must tolerate duplicate delivery.
- Partition keys and ordering requirements must be deliberate.
- Offset commit timing must be consistent with processing and persistence.
- Retries and poison-message handling must be observable.
- Use an Outbox pattern where atomic database update plus event publication is required.

Kafka is not a replacement for every HTTP call. Each interaction must be selected based on response needs, coupling, consistency, and failure behavior.

## 4. Service and data ownership

- Each service owns its domain behavior and persisted data.
- No service directly queries another service's database.
- Data required by another service is obtained through a documented API or integration event.
- Shared contracts must not become a shared database or a shared domain model that tightly couples services.
- Any shared library must be small, technically justified, and versioned deliberately.

The final service boundaries are intentionally not fixed by this initial document. They will be decided after the first practical service interaction and a focused domain-boundary review.

## 5. API Gateway direction

YARP is the planned gateway technology. The gateway will own external routing concerns such as route mapping and selected cross-cutting policies. Business rules remain inside their owning services.

The first gateway specification must define:
- Routes and destination addresses
- Forwarded headers and correlation identifiers
- Authentication/authorization responsibilities
- Timeout and error behavior
- Health and readiness behavior
- What the gateway explicitly must not own

## 6. Kafka direction

Apache Kafka is the selected messaging platform. RabbitMQ is not part of the planned stack.

A later Kafka specification must define:
- Broker and local development topology
- Topic naming and ownership
- Partition key and ordering requirements
- Producer acknowledgement and delivery configuration
- Consumer group identity and scaling behavior
- Serialization and schema versioning
- Offset commit policy
- Retry, backoff, and dead-letter strategy
- Duplicate handling and idempotency
- Observability and operational checks

## 7. Persistence direction

PostgreSQL is the selected relational database. Each service will own its database and migration lifecycle.

For local learning, a single PostgreSQL server may host multiple logically separate databases. This is a local convenience and does not imply that services share data ownership or credentials in production.

## 8. Resilience and operational direction

The architecture will progressively demonstrate:
- Timeouts and cancellation
- Bounded retries with backoff and jitter where appropriate
- Circuit breakers where repeated downstream failures justify them
- Health checks and readiness
- Structured logs and correlation IDs
- Distributed tracing and metrics
- Graceful shutdown and message-consumption lifecycle
- Configuration and secret management

## 9. Security direction

- Use HTTPS at externally exposed boundaries where applicable.
- Validate all external input.
- Keep credentials and tokens out of source control and logs.
- Apply authentication and authorization at appropriate boundaries.
- Use least-privilege database and Kafka credentials.
- Do not trust an incoming event solely because it arrived through Kafka.

## 10. Initial implementation sequence

1. Create the solution and two independent Web API services.
2. Run and health-check each service independently.
3. Implement one HTTP call between them using HttpClient.
4. Test normal responses and dependency failure.
5. Document the observed topology and trade-offs.
6. Add YARP and route requests through the gateway.
7. Add Kafka producer/consumer flow.
8. Add service-owned PostgreSQL persistence.
9. Add reliability, security, observability, containers, and CI.

Each increment requires a detailed specification and acceptance criteria before code is written.
