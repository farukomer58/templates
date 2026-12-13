# Repository Instructions for AI Coding Agents

These instructions apply to every AI agent and automated coding assistant working in this repository. Follow them in addition to the task-specific request.

## 1. Mission and product constraints

Build the Personal Management Platform described in `SPEC.md`.

Core product principles:
- Personal-first, useful defaults, progressive complexity.
- Modular monolith; do not introduce microservices without an approved decision.
- PostgreSQL is the source of truth.
- UI and future AI integrations must use the same application/domain services.
- Keep the first release focused on projects, tasks, inbox, notes, tags, time tracking, and search.
- Do not invent features or abstractions merely because they might be useful someday.
- Do not implement MCP, RAG, production auth, teams, generic workflow engines, or arbitrary page builders unless explicitly included in the task and approved scope.

## 2. Before changing code

1. Read this file and the relevant sections of `SPEC.md`.
2. Read `docs/ARCHITECTURE.md`, `docs/TESTING.md`, and relevant ADRs.
3. Inspect the existing repository structure and current implementation. Do not assume the project is empty.
4. Identify existing conventions, versions, and patterns. Reuse them unless there is a concrete reason not to.
5. For non-trivial changes, provide a short plan covering:
   - user-visible behavior;
   - affected modules;
   - data/API changes;
   - security and authorization implications;
   - tests to add or update.
6. Ask for clarification only when a missing decision materially changes the implementation or creates irreversible risk. Otherwise choose the simplest option consistent with the docs and record a decision if it affects architecture.

## 3. Implementation rules

- Prefer small, reviewable, end-to-end changes.
- Keep domain logic out of controllers, UI components, and persistence adapters.
- Controllers validate/translate HTTP requests and delegate to application services.
- Application services coordinate use cases and transaction boundaries.
- Domain rules/invariants belong in domain/application logic, not only in the UI.
- Persistence entities are not API DTOs.
- Validate at boundaries; enforce important invariants on the server.
- Use explicit types and meaningful names. Avoid `any`, unsafe casts, unexplained constants, and broad catch blocks.
- Do not duplicate business rules between frontend and backend. Frontend validation improves UX; backend validation is authoritative.
- Do not add a dependency when the platform or existing project already provides the capability.
- Do not add generic frameworks, base classes, factories, event buses, CQRS, or abstractions without a demonstrated use case.
- Avoid premature optimization. Measure before introducing caches or specialized infrastructure.
- Preserve backward compatibility for existing data and API consumers unless the task explicitly authorizes a breaking change.
- Never silently delete user data. Prefer archive and reversible operations.
- Never perform direct database writes from an AI agent integration; use application services.

## 4. Backend rules

- Kotlin + Spring Boot.
- PostgreSQL with Flyway migrations.
- Production schema changes must be migrations; never rely on Hibernate auto-DDL.
- Use DTOs for request/response contracts.
- Use transactions at application use-case boundaries.
- Use parameterized queries and safe persistence APIs.
- Inject `Clock` for time-dependent behavior.
- Use UTC instants for persistence and convert to user timezone for display.
- Enforce one active timer per owner/account boundary.
- Paginated queries must have deterministic ordering and a unique tie-breaker.
- Return consistent Problem Details errors; do not leak stack traces or secrets.
- Keep module dependencies explicit. A module must not reach into another module's repositories.

## 5. Frontend rules

- Next.js App Router + TypeScript.
- Build responsive layouts from mobile upward.
- Use semantic HTML and accessible controls.
- Keep server state, local UI state, and form state distinct.
- Avoid unnecessary global state.
- Use a shared API client and typed API contracts.
- Handle loading, empty, error, success, and disabled states.
- Do not create dead controls or decorative buttons that imply functionality.
- Avoid modal-heavy workflows and excessive visual density.
- Keep primary content and actions visually dominant; secondary metadata should be quieter.
- Do not invent a design system library if a small set of shared components and tokens is enough.

## 6. Database and migration rules

- Every migration is immutable after it has been applied in a shared environment.
- Use forward-only migrations; if a correction is needed, add a new migration.
- Add constraints and indexes that support actual invariants and query patterns.
- Define foreign-key deletion behavior explicitly.
- Use UUID identifiers.
- Add ownership/account scoping to all user-owned data before enabling multi-user production access.
- Test migrations against a clean database and an upgrade from the previous schema.
- Never use production data in local fixtures or tests.

## 7. Security and privacy

- Never commit secrets, tokens, passwords, private keys, personal notes, or real user exports.
- Do not log note bodies, task descriptions, credentials, tokens, or other sensitive content.
- Treat Markdown and imported content as untrusted input. Sanitize rendered HTML or disable raw HTML.
- Enforce authorization in backend use cases, not only in the UI.
- Do not expose unrestricted SQL, filesystem access, shell execution, or arbitrary tool execution to agents.
- Any future agent write capability must be scoped, auditable, revocable, and protected against duplicate retries.
- Never claim production authentication or secure multi-user isolation exists unless implemented and tested.

## 8. Testing and determinism

Follow `docs/TESTING.md`.

At minimum:
- Add unit tests for domain rules and application use cases.
- Add integration tests for persistence and Flyway using real PostgreSQL.
- Add API tests for validation, status codes, and error contracts.
- Add frontend tests for meaningful user interactions and states.
- Add browser tests for critical end-to-end workflows.
- Use fixed clocks, deterministic fixtures, stable ordering, and controlled external dependencies.
- Do not weaken, skip, or delete a test merely to make a change pass. Explain any unavoidable skip.
- Run formatting, lint, type checks, tests, and build relevant to the changed areas.
- Report exactly which commands ran and whether they passed.

## 9. Dependency and configuration changes

- Pin versions and commit lockfiles.
- Explain why a new dependency is needed.
- Keep `.env.example` free of real values.
- Validate required configuration at startup and provide actionable errors.
- Do not change runtime versions or major framework versions without an explicit task or ADR.

## 10. Documentation requirements

Update documentation when changing:
- architecture or module boundaries;
- API contracts;
- database schema;
- setup/configuration;
- security/authentication/authorization;
- agent or MCP capabilities;
- test commands or quality gates;
- user-visible workflows.

For architectural decisions, create an ADR in `docs/adr/` using the template in `docs/adr/0000-template.md`.

## 11. Definition of done

A task is done only when:
- acceptance criteria are met;
- implementation follows existing architecture and these instructions;
- tests cover the changed behavior and relevant regressions;
- formatting/lint/type checks/build pass where applicable;
- migrations and API docs are updated if needed;
- documentation is updated;
- no secrets or unrelated generated files are included;
- the final report summarizes behavior, key files, migration/API impact, checks run, and known limitations.

## 12. Agent response format

For completed work, report:
1. **Implemented:** concise behavior summary.
2. **Files changed:** important paths.
3. **Data/API impact:** migrations and contract changes, or “none”.
4. **Validation:** exact commands and results.
5. **Limitations/next steps:** only real outstanding items.

Do not state that a command passed unless it was actually executed and its result observed.
