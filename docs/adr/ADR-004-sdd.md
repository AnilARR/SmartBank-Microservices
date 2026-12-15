# ADR-004: Use Specification-Driven Development

- **Status:** Proposed
- **Date:** 2026-12-15

## Context

The project is intended to refresh disciplined engineering practices, not only produce code. Architecture and feature behavior should be understandable and testable before implementation begins.

## Decision

Use Specification-Driven Development (SDD). Requirements, feature specifications, acceptance criteria, architecture decisions, and implementation plans precede the relevant code changes.

Repository-level agent instructions will be maintained in AGENTS.md. Tool-specific instruction files may point to the canonical instructions.

## Alternatives considered

- **Code-first exploration:** fast for small experiments but can leave architectural intent and acceptance criteria implicit.
- **Design-only documentation:** insufficient because the project must also validate behavior through working code and tests.

## Consequences

Positive:
- Makes scope, design, and expected behavior explicit.
- Helps keep AI coding agents and human contributors aligned.
- Supports traceability from requirement to test.

Trade-offs:
- Requires documentation maintenance.
- Specifications must stay appropriately small and evolve with validated learning.
