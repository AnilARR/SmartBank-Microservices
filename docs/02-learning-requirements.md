# SmartBank Learning Requirements

- **Status:** Draft
- **Parent:** [Project overview](01-project-overview.md)

This document defines the capabilities the learning project should demonstrate. Detailed feature-level specifications and test cases will be added before implementing each increment.

## 1. Functional learning requirements

| ID | Requirement | Expected demonstration |
|---|---|---|
| LRN-001 | Independent services | At least two ASP.NET Core services build and run separately. |
| LRN-002 | Independent configuration | Each service has its own configuration and listening endpoint. |
| LRN-003 | HTTP communication | One service calls another through a typed or named HttpClient. |
| LRN-004 | Failure behavior | Caller handles timeout, unavailable destination, and non-success response. |
| LRN-005 | API Gateway | Gateway routes external requests to the intended service. |
| LRN-006 | Kafka producer | A service publishes a documented event to a Kafka topic. |
| LRN-007 | Kafka consumer | Another service consumes and processes the event. |
| LRN-008 | Consumer groups | Demonstrate consumer-group membership and partition assignment. |
| LRN-009 | Delivery safety | Demonstrate duplicate-safe event handling and explain offset commits. |
| LRN-010 | PostgreSQL ownership | Each service persists and migrates its own data without cross-service database access. |
| LRN-011 | Containerized runtime | Services and local dependencies can be run using Docker Compose. |
| LRN-012 | Automated validation | Unit and integration tests verify service behavior and contracts. |
| LRN-013 | Observability | Correlation and trace context can be followed across service boundaries. |
| LRN-014 | Security | External APIs are protected and service secrets are not committed. |
| LRN-015 | CI | Pull requests run automated build and test checks. |

## 2. Quality requirements

- **Maintainability:** service responsibilities and contracts are documented.
- **Reliability:** timeouts, retries, cancellation, and message failure behavior are explicit.
- **Observability:** logs are structured and requests/events can be correlated.
- **Security:** least privilege, safe secret handling, and input validation are applied.
- **Testability:** services can be tested independently and through integration tests.
- **Portability:** local setup is documented and reproducible on the developer's Mac environment.
- **Simplicity:** each increment introduces only the infrastructure needed for its learning objective.

## 3. Initial acceptance criteria

### Independent service execution

- **AC-001:** Each initial service can be started without starting the other service.
- **AC-002:** Each service exposes a health endpoint and responds independently.
- **AC-003:** Each service uses a distinct local address/port documented in its configuration.

### HTTP service communication

- **AC-004:** A request to the calling service triggers an HTTP request to the target service.
- **AC-005:** The caller returns a documented response when the target succeeds.
- **AC-006:** Timeout and target-unavailable scenarios are handled without an unhandled process failure.
- **AC-007:** The target service can be replaced or stopped without requiring the caller to share its code or database.

### Kafka communication

- **AC-008:** A producer publishes an event matching the documented schema.
- **AC-009:** A consumer in the intended consumer group receives and processes the event.
- **AC-010:** The consumer's behavior when it receives the same event more than once is tested.
- **AC-011:** The project documents how offsets and retries are handled.
- **AC-012:** A failed event can be inspected and does not disappear silently.

### Data ownership

- **AC-013:** Each service reads and writes only its own database.
- **AC-014:** Service-to-service data exchange uses an API or an event contract.
- **AC-015:** Database schema changes are applied through service-owned migrations.

## 4. Constraints and assumptions

- The developer environment is macOS on Apple Silicon.
- The project will target .NET 10, subject to SDK and package compatibility checks at implementation time.
- PostgreSQL and Kafka will run locally during the learning phase, likely using containers.
- The first implementation increment will prioritize HTTP communication before Kafka so the two interaction styles can be compared.
- Banking data is synthetic and has no real financial value.

## 5. Open questions

The following decisions must be settled in the relevant design documents before implementation:

1. Exact initial service examples and their API contracts.
2. Whether to run one PostgreSQL server with separate databases or schemas during local development.
3. Kafka distribution and local container configuration.
4. Event serialization and schema evolution approach.
5. Retry and dead-letter topic naming and policy.
6. Authentication authority and local token strategy.
