# Claude Code Instructions

Use [AGENTS.md](AGENTS.md) as the canonical repository instruction file. Read it before planning or changing files.

Follow Specification-Driven Development:
1. Inspect the relevant requirements and specifications.
2. Identify missing decisions and acceptance criteria.
3. Propose or update the specification and implementation plan before coding.
4. Wait for review when the specification or material design decisions are unresolved.
5. Implement only the approved scope.
6. Run and report relevant validation.
7. Update documentation and ADRs when decisions or behavior change.

Do not create application code during the current documentation and architecture phase. Do not introduce RabbitMQ; Apache Kafka is the selected messaging technology.
