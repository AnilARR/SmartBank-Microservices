# ADR-002: Use Apache Kafka for Event Streaming

- **Status:** Proposed
- **Date:** 2026-12-15

## Context

The project needs hands-on practice with asynchronous service communication and event-driven architecture. Apache Kafka is the selected messaging technology.

## Decision

Use Apache Kafka for the project's event streaming and asynchronous integration scenarios. RabbitMQ is not part of the selected technology stack.

## Alternatives considered

- **Synchronous HTTP only:** useful for immediate request/response but does not demonstrate decoupled event consumption.
- **RabbitMQ:** a capable broker, but not selected for this project because Kafka is the intended learning focus.

## Consequences

Positive:
- Enables practical work with topics, partitions, keys, consumer groups, offsets, and replay.
- Demonstrates producer/consumer separation and event-driven workflows.

Trade-offs:
- Requires understanding partitioning, ordering, offset management, and consumer-group behavior.
- Duplicate delivery and processing failures must be handled deliberately.
- Local operation and schema evolution add infrastructure and design work.
