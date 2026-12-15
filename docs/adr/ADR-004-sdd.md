# ADR-004: Use Specification-Driven Development

- **Status:** Proposed
- **Date:** 2026-12-15

## Context

SmartBank is a coherent mini-banking application with multiple business capabilities and distributed workflows. Requirements, business rules, architecture, and failure behavior must be explicit and testable before implementation. The project also aims to maintain disciplined engineering practices across human and AI-assisted development.

## Decision

Use Specification-Driven Development (SDD). Product requirements, feature specifications, acceptance criteria, architecture decisions, and implementation plans precede the relevant code changes.

Repository-level agent instructions will be maintained in AGENTS.md. Tool-specific instruction files may point to this canonical document. Each delivered capability must be validated against its acceptance criteria and updated documentation.

## Alternatives considered

- **Code-first exploration:** can be useful for isolated experiments but risks leaving business rules, financial invariants, and distributed failure behavior implicit.
- **Design-only documentation:** insufficient because the application must deliver working, tested customer and banking workflows.

## Consequences

Positive:
- Makes business scope, expected behavior, and design explicit.
- Supports traceability from requirements to implementation and tests.
- Helps keep AI coding agents and human contributors aligned.
- Encourages deliberate handling of financial correctness and distributed failure.

Trade-offs:
- Requires documentation maintenance and review.
- Specifications must remain focused and evolve when validated requirements change.
