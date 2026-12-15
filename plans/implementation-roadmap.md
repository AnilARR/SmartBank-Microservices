# Implementation Roadmap

- **Status:** Proposed
- **Rule:** Each increment requires a reviewed specification and acceptance criteria before coding.

## Increment 0 — Repository and SDD foundation

- Establish repository instructions and documentation structure.
- Record project scope, requirements, architecture direction, and ADRs.
- Review and resolve initial design questions.

## Increment 1 — Independent .NET services

- Create the .NET solution.
- Create two independent ASP.NET Core Web API services.
- Configure separate ports and health endpoints.
- Build and run each service independently.
- Add minimal tests and document local commands.

## Increment 2 — Synchronous service communication

- Define an API contract between the services.
- Configure HttpClient through dependency injection.
- Configure base addresses and timeouts.
- Handle cancellation, unsuccessful responses, and service unavailability.
- Test both successful and failure scenarios.

## Increment 3 — API Gateway

- Introduce YARP.
- Define routes and destinations.
- Validate forwarding, headers, errors, and health behavior.
- Confirm business rules remain in services.

## Increment 4 — Kafka fundamentals and integration

- Start Kafka locally.
- Define event contracts and topics.
- Implement a producer and consumer.
- Demonstrate consumer groups, partition keys, offsets, and duplicate delivery.
- Add retry and dead-letter behavior.

## Increment 5 — PostgreSQL and service data ownership

- Add PostgreSQL persistence.
- Give each service an owned database.
- Add migrations and integration tests.
- Prohibit cross-service database access.

## Increment 6 — Reliability patterns

- Add idempotent processing.
- Demonstrate retry, backoff, timeout, and circuit breaker.
- Add Outbox and Inbox patterns where required.
- Model a distributed workflow and compensation where appropriate.

## Increment 7 — Production engineering

- Add authentication and authorization.
- Add structured logs, metrics, and distributed tracing.
- Add Dockerfiles and Docker Compose.
- Add GitHub Actions build and test pipeline.
- Document operations, configuration, and failure recovery.

## Completion definition

An increment is complete when its approved acceptance criteria pass, relevant automated tests pass, documentation is current, and known limitations are recorded.
