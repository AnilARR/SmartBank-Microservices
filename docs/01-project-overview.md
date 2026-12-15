# SmartBank Project Overview

- **Status:** Draft
- **Project type:** Hands-on architecture refresher and demonstration
- **Domain example:** Digital banking
- **Development method:** Specification-Driven Development (SDD)

## 1. Purpose

SmartBank is a small illustrative application used to practise designing, implementing, testing, and operating a distributed system built from independent .NET services.

The primary purpose is to refresh practical microservices engineering skills. The banking scenario provides familiar business interactions, but the project is not intended to recreate a complete bank or payment network.

## 2. Learning objectives

By completing the project, a developer should be able to:

1. Explain the difference between a monolith and independently deployable services.
2. Create and run multiple ASP.NET Core Web API services in one repository.
3. Configure each service with its own settings, dependencies, health endpoint, and persistence boundary.
4. Explain and implement synchronous service-to-service HTTP communication.
5. Introduce an API Gateway and explain routing responsibilities.
6. Explain Kafka brokers, topics, partitions, keys, producers, consumers, consumer groups, offsets, and delivery semantics.
7. Publish and consume versioned integration events.
8. Reason about duplicate messages, retries, poison messages, ordering, and eventual consistency.
9. Design database ownership and migrations for independently managed services.
10. Apply resilience, security, testing, observability, containerization, and CI/CD practices.
11. Explain trade-offs and failure behavior as a senior engineer.

## 3. Scope

The project will grow incrementally. The initial scope is intentionally small:

- A solution containing at least two independently runnable .NET Web API services.
- One service exposes an API that another service can call over HTTP.
- Each service can be started and tested independently.
- Later increments introduce an API Gateway, Kafka, PostgreSQL, Docker Compose, automated tests, and operational tooling.

The illustrative banking capabilities may include customer information, accounts, transfers, transaction history, and notifications. Exact service boundaries will be agreed in the architecture specification rather than assumed in advance.

## 4. Non-goals

- Processing real money or connecting to real banking rails.
- Using real customer or payment data.
- Building a production-certified banking product.
- Implementing every enterprise infrastructure component at the beginning.
- Introducing Kubernetes or cloud deployment before the local architecture is understood.
- Treating every business noun or database table as a separate microservice.

## 5. Design principles

- Learn one architectural concept at a time.
- Prefer runnable, observable increments over large speculative designs.
- Keep service ownership and contracts explicit.
- Use HTTP for request/response interactions where immediate results are required.
- Use Apache Kafka for suitable asynchronous event-driven interactions.
- Preserve data ownership; no cross-service database access.
- Design for partial failure and duplicate delivery.
- Document decisions and trade-offs.
- Keep the implementation proportional to the learning objective.

## 6. Technology direction

| Concern | Planned technology |
|---|---|
| Runtime and language | .NET 10 and C# |
| HTTP services | ASP.NET Core Web API |
| Gateway | YARP |
| Event streaming | Apache Kafka |
| Database | PostgreSQL |
| Data access | Entity Framework Core where appropriate |
| Local infrastructure | Docker and Docker Compose |
| Source control | GitHub |
| CI | GitHub Actions |

Exact package versions, hosting topology, and infrastructure configuration will be defined before implementation.

## 7. Success criteria

The project is successful when a developer can run the services locally, demonstrate HTTP and Kafka communication, trace a request or event across service boundaries, explain data ownership and failure handling, and validate the behavior using automated tests.

## 8. Safety and data handling

All domain data must be synthetic. Do not commit credentials, secrets, access tokens, personal customer data, or real banking information.
