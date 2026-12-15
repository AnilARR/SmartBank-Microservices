# Skill: Specification-Driven Development Workflow

## Purpose

Apply a consistent specification-first workflow to SmartBank changes. This skill supplements, and does not replace, the repository-wide rules in [AGENTS.md](../../AGENTS.md).

## When to use

Use this workflow before implementing a feature, changing an API or event contract, modifying service boundaries, changing infrastructure, or altering a material architecture decision.

## Inputs

- User goal or problem statement
- Existing project requirements and specifications
- Existing architecture documents and ADRs
- Repository implementation and tests, once code exists

## Procedure

### 1. Inspect

Read the applicable project overview, requirements, feature specifications, ADRs, and implementation plan. Inspect existing behavior before proposing changes.

### 2. Specify

Create or update a focused specification. State the problem, goals, non-goals, behavior, contracts, data ownership, errors, security, reliability, and observability requirements that apply.

### 3. Define acceptance criteria

Use stable IDs such as `AC-001`. Each criterion must be verifiable and should describe observable behavior rather than prescribing unnecessary implementation details.

### 4. Design

Describe affected services and boundaries, synchronous or asynchronous communication, API/event contracts, persistence ownership, failure behavior, and compatibility considerations. Record material choices in an ADR.

### 5. Plan

Break the approved work into small, ordered tasks. Identify dependencies and the tests that will prove completion.

### 6. Review gate

Do not implement while required specifications or material decisions remain unresolved. Present assumptions and open questions for review.

### 7. Implement

Make the smallest change that satisfies the approved specification. Avoid unrelated refactoring and undocumented scope expansion.

### 8. Validate

Run the relevant build, unit tests, integration tests, contract tests, and manual checks. Report exact commands and observed results. Never claim an unexecuted test passed.

### 9. Close the loop

Update the specification, acceptance criteria, ADRs, diagrams, README, and roadmap when actual behavior or decisions change.

## Output expected from an SDD task

- Specification changes
- Acceptance criteria
- Design or ADR changes when needed
- Ordered implementation plan
- Validation plan
- Explicit open questions and assumptions

## SmartBank constraints

- .NET 10 and ASP.NET Core are the planned application stack.
- Apache Kafka is the selected event streaming technology; do not substitute RabbitMQ.
- PostgreSQL is the selected relational database.
- Services own their data; no direct cross-service database access.
- The current phase is documentation and design. Do not create application code until the relevant specification is reviewed.
