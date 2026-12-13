# Product and Engineering Roadmap

This roadmap is intentionally outcome-based. A phase is complete when its acceptance criteria work, not when every possible feature has been added.

## Phase 0 — Engineering foundation

**Outcome:** predictable local development and a responsive application shell.

- [ ] Decide monorepo structure and pin toolchain versions.
- [ ] Create Next.js TypeScript frontend.
- [ ] Create Kotlin Spring Boot backend.
- [ ] Add PostgreSQL Docker Compose service.
- [ ] Configure Flyway and a first migration.
- [ ] Add health/readiness endpoints.
- [ ] Add environment configuration and safe `.env.example`.
- [ ] Add formatting, lint, type-check, tests, and build to CI.
- [ ] Establish frontend design tokens and accessible primitives.
- [ ] Build responsive navigation shell and empty dashboard.
- [ ] Document exact setup and commands.

**Exit criteria:** a new developer/agent can clone, configure, run, test, and build the project using documented commands.

## Phase 1 — Core work management

**Outcome:** manage projects and tasks without notes or time tracking being prerequisites.

- [ ] Projects CRUD and archive/restore.
- [ ] Tasks CRUD and state transitions.
- [ ] Inbox capture and triage.
- [ ] Tags.
- [ ] Global task list with filters and sorting.
- [ ] Board view grouped by task status.
- [ ] Project overview and task view.
- [ ] Backend validation and integration tests.
- [ ] Browser tests for create/update/complete workflows.

**Exit criteria:** user can organize real work in projects and tasks on desktop and mobile.

## Phase 2 — Notes and time

**Outcome:** connect knowledge and effort to work.

- [ ] Markdown notes CRUD and search.
- [ ] Link notes to projects.
- [ ] Link notes to tasks if the use case is confirmed.
- [ ] Global search across projects, tasks, and notes.
- [ ] Persistent active timer.
- [ ] Time entry creation/editing and summaries.
- [ ] Project page shows tasks, notes, and time.
- [ ] Timer concurrency and persistence tests.

**Exit criteria:** user can capture knowledge, find it, and track time against work.

## Phase 3 — Personal workflow improvements

**Outcome:** adapt common views without turning the product into a no-code platform.

- [ ] Saved filters/views.
- [ ] Dashboard widget ordering.
- [ ] Keyboard shortcuts for common capture/navigation actions.
- [ ] Basic custom fields only where actual use cases justify them.
- [ ] Export/backup format and restore procedure.
- [ ] Accessibility and mobile UX review.

**Exit criteria:** customization improves daily workflows without creating an unmaintainable schema engine.

## Phase 4 — Hosted application

**Outcome:** secure access from anywhere.

- [ ] Select hosting and deployment architecture.
- [ ] Implement production authentication.
- [ ] Add owner/account scoping to all data and queries.
- [ ] Add per-application authorization policies.
- [ ] Configure HTTPS, secrets, backups, restore drills, monitoring, and rate limits.
- [ ] Security review and threat model.
- [ ] Data export and account deletion strategy.
- [ ] Test cross-account access denial.

**Exit criteria:** production deployment is secure, recoverable, observable, and authorization-tested.

## Phase 5 — Agent interoperability

**Outcome:** agents can safely work with platform data.

- [ ] Define agent identity and permission scopes.
- [ ] Add audit records for agent actions.
- [ ] Define versioned, stable API contracts.
- [ ] Add idempotency for retryable writes.
- [ ] Implement MCP server with a small curated tool set.
- [ ] Add read-only mode and explicit write scopes.
- [ ] Add confirmation policy for destructive/high-impact actions.
- [ ] Test prompt-injection boundaries and unauthorized access.
- [ ] Expose provenance for agent-created/modified content.

**Exit criteria:** an agent can perform approved operations through the same business rules as the UI, and every write is attributable and revocable.

## Phase 6 — Retrieval and intelligence

**Outcome:** AI can retrieve relevant knowledge with trustworthy source context.

- [ ] Define which content types and projects are eligible for indexing.
- [ ] Define deletion, archive, permission-change, and re-index behavior.
- [ ] Build retrieval evaluation dataset from synthetic or explicitly approved content.
- [ ] Start with PostgreSQL full-text search if sufficient.
- [ ] Add embeddings/vector retrieval only when semantic search demonstrates value.
- [ ] Return source references and snippets with retrieval results.
- [ ] Enforce authorization before returning retrieved content.
- [ ] Add evaluation for relevance, freshness, citation correctness, and data leakage.

**Exit criteria:** retrieval is permission-aware, traceable, evaluated, and can be disabled or rebuilt.

## Deferred / only if justified

- Team collaboration and shared workspaces.
- Calendar/email integrations.
- Attachments and file storage.
- Recurrence engine.
- Advanced custom fields and workflows.
- Notifications.
- Native mobile apps.
- Microservices, event bus, Kubernetes, and distributed workers.
