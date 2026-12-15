# Increment 1 — Service Platform Foundation

- **Status:** Approved by user — Implementation authorized
- **Parent roadmap:** [Implementation roadmap](implementation-roadmap.md)
- **Target framework:** .NET 10 / ASP.NET Core 10
- **Development platform:** macOS Apple Silicon (arm64)
- **Scope:** Application hosting and engineering conventions only
- **Implementation authorization:** User approved the plan on 2026-12-15. Implementation is authorized within the scope and acceptance criteria below.

## 1. Purpose

Establish the smallest useful, repeatable foundation for independently runnable SmartBank ASP.NET Core services. This increment validates the solution structure, service-host conventions, configuration boundaries, health endpoints, logging baseline, and automated test approach.

This is a platform foundation, not a banking feature release. The result must be buildable, testable, understandable, and ready for later increments without prematurely introducing gateway, messaging, persistence, or business-domain coupling.

## 2. Goals

- Pin and consistently use the .NET 10 SDK.
- Establish a maintainable .NET solution and source/test layout.
- Define shared build conventions and central NuGet package version management.
- Establish a reusable, minimal ASP.NET Core service-host pattern.
- Prove that approved service hosts can start and run independently.
- Provide liveness and readiness health endpoints with clear semantics.
- Establish environment-aware configuration and structured application logging.
- Add automated tests for host startup, health behavior, and service isolation.
- Document local build, run, and test commands.

## 3. Explicit non-goals

The following are deliberately deferred:

- YARP API Gateway, public routing, and gateway policies — Increment 2.
- Inter-service HTTP clients, typed HttpClient registrations, and resilience policies — Increment 2.
- Apache Kafka, topics, producers, consumers, Outbox/Inbox, and dead-letter handling — Increment 3.
- PostgreSQL, EF Core, migrations, repositories, and persistence — Increment 4.
- Banking business endpoints, customer onboarding, account opening, authentication, transfer, ledger, and transaction workflows — their respective approved feature increments.
- OpenAI, RAG, pgvector, AI Assistant behavior, and MCP implementation — AI increment.
- Dockerfiles, Docker Compose orchestration, container deployment, and CI/CD workflows — later infrastructure/hardening scope.
- Kubernetes, .NET Aspire, service mesh, distributed tracing backend, metrics platform, and deployment automation.
- Premature shared domain models, generic repository frameworks, or a large cross-service shared library.

No real customer data, payment rails, or real funds are involved. Use synthetic/local data only.

## 4. Proposed initial service-host scope

The detailed microservices architecture identifies the eventual business capabilities, but it does not require every service to be scaffolded in this increment.

**Approved initial host scope:** create two minimal, independently runnable ASP.NET Core hosts aligned with the first customer journey:

1. `CustomerService` — host foundation only; no customer CRUD or persistence.
2. `AccountService` — host foundation only; no account CRUD, balance, or persistence.

These two hosts are proposed to prove independent startup, configuration, health, and test boundaries. They will contain only platform-level endpoints in this increment.

The Identity Service is not included in this initial host set because the initial authentication approach and whether a dedicated Identity Service is required in the first vertical slice remain open in the architecture document. The remaining services will be added when their service specifications and implementation increments are reviewed.

If the user prefers a different initial host set, resolve that before implementation.

## 5. Proposed repository and solution layout

Exact names can be adjusted during review, but keep the layout explicit and avoid unnecessary abstractions.

```text
SmartBank-Microservices/
├── global.json
├── SmartBank.sln
├── Directory.Build.props
├── Directory.Packages.props
├── .editorconfig
├── src/
│   ├── Services/
│   │   ├── CustomerService/
│   │   │   ├── CustomerService.csproj
│   │   │   └── Program.cs
│   │   └── AccountService/
│   │       ├── AccountService.csproj
│   │       └── Program.cs
│   └── BuildingBlocks/
│       └── (no project unless a concrete shared platform need is demonstrated)
├── tests/
│   ├── CustomerService.UnitTests/
│   ├── CustomerService.IntegrationTests/
│   ├── AccountService.UnitTests/
│   └── AccountService.IntegrationTests/
├── docs/
├── specifications/
└── plans/
```

Do not create empty BuildingBlocks projects or placeholder projects for all future services. Add a shared project only when a real, stable cross-cutting need exists and its dependency direction is documented.

## 6. SDK and build conventions

### 6.1 SDK pinning

- Add `global.json` targeting the verified .NET 10 SDK version available in the development environment at implementation time (currently 10.0.405).
- Use an appropriate patch-level roll-forward policy so compatible servicing updates can be adopted without silently moving to another major/minor SDK.
- Verify SDK selection from the repository root using `dotnet --version`.

### 6.2 Central build properties

Use `Directory.Build.props` for shared, non-domain build settings, subject to review:

- Target framework: `net10.0`.
- Nullable reference types enabled.
- Implicit usings enabled.
- Consistent language and analysis settings supported by the selected SDK.
- Deterministic builds.
- Consistent warnings policy; do not enable warnings-as-errors until the initial baseline is clean and the team agrees on analyzer scope.

Avoid duplicating common properties in every project.

### 6.3 Central package management

Use `Directory.Packages.props` for centrally managed NuGet package versions.

- Every direct package dependency must have a centrally declared version.
- Do not add packages without a concrete requirement.
- Prefer framework-provided capabilities where sufficient.
- Select package versions compatible with .NET 10 at implementation time and validate restore/build.
- Do not add Kafka, database, YARP, AI, or MCP packages in this increment.

### 6.4 Code style

Add a modest `.editorconfig` baseline for C# formatting and common conventions. Avoid an extensive analyzer package stack before there is a demonstrated need.

## 7. Service-host conventions

Each approved service host must:

- Be a standalone ASP.NET Core Web API executable project.
- Have its own project file, entry point, configuration, and test projects.
- Start independently without requiring another SmartBank service.
- Avoid references to another service's implementation or data layer.
- Use built-in dependency injection and configuration.
- Use asynchronous APIs and propagate cancellation tokens when I/O is introduced in later increments.
- Expose only platform health endpoints in this increment.
- Fail clearly for invalid required configuration; do not silently substitute production-looking values.
- Keep service-specific settings separate and environment-aware.

Do not introduce a shared service-host framework in this increment. First establish the simplest working pattern in each host. Extract a shared component only if duplication is real, stable, and justified.

## 8. Health endpoint semantics

Provide explicit health endpoints for each service. Proposed paths:

- `GET /health/live` — process liveness. Returns healthy when the process is running and able to respond. It must not depend on future external infrastructure.
- `GET /health/ready` — readiness to receive the service's current workload. In this increment, with no external dependencies, it reports ready when host initialization is complete.

Use ASP.NET Core health-check facilities where appropriate. Keep liveness and readiness distinct so later infrastructure checks can be added to readiness without causing dependency failures to trigger restart loops through liveness.

Response format and status-code behavior should be consistent across both hosts and covered by tests. Do not report database or Kafka health in this increment because those dependencies do not yet exist.

## 9. Configuration and secrets

- Use standard ASP.NET Core configuration providers and environment-specific settings.
- Keep non-secret local defaults limited to safe development values.
- Do not commit API keys, credentials, tokens, certificates, or machine-specific secrets.
- No external secrets provider is required in this increment.
- Document how future secrets will be supplied through environment variables or an approved secret store.
- Do not add unnecessary configuration frameworks.

## 10. Logging and diagnostics baseline

- Use built-in `ILogger<T>` and structured message templates.
- Include service identity in startup/logging context where practical.
- Do not log secrets, credentials, tokens, or sensitive customer data.
- Keep logs useful for local diagnosis.
- Distributed tracing, metrics export, dashboards, and centralized log aggregation remain deferred until a later observability specification.

## 11. Testing strategy

### Unit tests

- Establish the selected xUnit test conventions.
- Test any non-trivial platform helper behavior introduced in this increment.
- Do not create empty tests solely to increase project count.

### Integration tests

Use ASP.NET Core integration testing (for example, `WebApplicationFactory` from the compatible ASP.NET Core testing package) to verify:

- Each service host starts in the test process.
- Liveness endpoint returns the agreed success status and payload.
- Readiness endpoint returns the agreed success status and payload.
- Health endpoints do not require Kafka, PostgreSQL, or another service.
- Service-specific configuration is isolated.
- A test for one service does not start or depend on the other service.

### Build and validation

The implementation must record actual command output/results for:

- `dotnet --version`
- `dotnet restore`
- `dotnet build`
- `dotnet test`
- Independent local startup and HTTP checks for each service.

Do not claim validation passed unless the command was run and its result observed.

## 12. Proposed local developer workflow

After implementation is approved, the expected workflow should be documented with exact commands. Illustrative commands (final project paths to be confirmed):

```bash
dotnet --version
dotnet restore
dotnet build
dotnet test

dotnet run --project src/Services/CustomerService
dotnet run --project src/Services/AccountService
```

Assign distinct, documented local HTTP/HTTPS ports to the two hosts. Confirm the selected ports do not conflict with existing local applications. Do not hard-code machine-specific URLs into source code.

## 13. Proposed implementation tasks

| ID | Task | Expected result |
|---|---|---|
| I1-T01 | Add .NET SDK pinning | Repository selects approved .NET 10 SDK |
| I1-T02 | Create solution and folder structure | One solution with explicit service/test organization |
| I1-T03 | Add central build properties | Consistent target framework and compiler settings |
| I1-T04 | Add central package management | Package versions centrally controlled |
| I1-T05 | Add code-style baseline | Consistent basic C# formatting |
| I1-T06 | Create Customer Service host | Independently runnable minimal API host |
| I1-T07 | Create Account Service host | Independently runnable minimal API host |
| I1-T08 | Add liveness/readiness endpoints | Consistent health behavior in both hosts |
| I1-T09 | Add logging/configuration baseline | Environment-aware host configuration and structured logs |
| I1-T10 | Add unit/integration test projects | Host and health behavior verified |
| I1-T11 | Update developer documentation | Exact build, test, and run instructions |
| I1-T12 | Validate and record evidence | Restore/build/tests and independent startup verified |

## 14. Acceptance criteria

- **AC-I1-001 — SDK selection:** Running `dotnet --version` from the repository root selects the approved .NET 10 SDK.
- **AC-I1-002 — Solution restore:** The solution restores successfully on the supported macOS arm64 development environment.
- **AC-I1-003 — Solution build:** All projects in the solution build successfully with no unexplained warnings or errors.
- **AC-I1-004 — Independent startup:** CustomerService starts without AccountService, and AccountService starts without CustomerService.
- **AC-I1-005 — Liveness:** Each service returns the agreed healthy response from `/health/live` while its process is responsive.
- **AC-I1-006 — Readiness:** Each service returns the agreed ready response from `/health/ready` after host initialization.
- **AC-I1-007 — Dependency independence:** Health endpoints do not depend on Kafka, PostgreSQL, YARP, or other SmartBank services in this increment.
- **AC-I1-008 — Configuration isolation:** Each service can use its own configuration and distinct local ports without relying on the other service's settings.
- **AC-I1-009 — Package governance:** Direct NuGet package versions are centrally managed; no unnecessary major technology dependencies are introduced.
- **AC-I1-010 — Automated tests:** Unit and integration tests pass and verify the agreed host and health behavior.
- **AC-I1-011 — Logging and secrets:** Logs use structured templates and do not expose secrets; no secrets or machine-specific configuration are committed.
- **AC-I1-012 — Documentation:** A developer can follow documented commands to restore, build, test, and run each service independently.
- **AC-I1-013 — Scope control:** No YARP, Kafka, PostgreSQL/EF Core, Docker deployment, banking business workflow, OpenAI, or MCP implementation is introduced in this increment.

## 15. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Scaffolding too many services creates maintenance without business value | Start with the two proposed hosts; add further services with their reviewed feature specifications |
| Shared abstractions couple services prematurely | Keep hosts self-contained; extract only proven stable platform needs |
| Health checks accidentally depend on infrastructure | Keep liveness process-only and readiness limited to dependencies actually required by the current service |
| Package versions drift | Use central package management and verify restore |
| Local port conflicts | Confirm and document ports before implementation |
| Scope expands into gateway, database, or messaging | Enforce the explicit non-goals and roadmap increment boundaries |

## 16. Decisions requiring user review

The user reviewed and approved the following decisions on 2026-12-15:

1. **Initial service hosts:** CustomerService and AccountService are the only two minimal hosts in Increment 1; Identity and other services are added in later approved increments.
2. **Health routes:** `/health/live` and `/health/ready`.
3. **Test approach:** xUnit with ASP.NET Core integration tests using `WebApplicationFactory`.
4. **Build policy:** central package management and shared build properties; warnings-as-errors deferred until the baseline is clean.
5. **Scope boundary:** YARP, Kafka, PostgreSQL/EF Core, Docker deployment, business functionality, AI, and MCP remain excluded from Increment 1.

## 17. Completion and change control

Increment 1 is complete only when all approved acceptance criteria have validation evidence, the relevant tests pass, developer documentation is updated, and known limitations are recorded.

Any change to the approved service set, dependency stack, or increment boundary must be reviewed before implementation. Material technology or architecture changes require an ADR update or a new ADR.

**Current state:** Approved for implementation. Implementation and validation evidence will be recorded in this document before the increment is marked complete.
