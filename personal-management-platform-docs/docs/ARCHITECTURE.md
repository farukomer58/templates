# Architecture

## 1. Architectural style

Use a modular monolith with a single backend application and PostgreSQL database. The modules represent business capabilities, not independently deployable services.

The architecture should make it possible to add hosted authentication and agent interfaces without requiring a rewrite. It should not implement those future systems before they are needed.

## 2. High-level structure

```text
Browser (Next.js)
    |
    | HTTPS / JSON REST API
    v
Kotlin + Spring Boot
    |
    +-- projects
    +-- tasks
    +-- notes
    +-- tags
    +-- time
    +-- search
    +-- identity (local adapter initially)
    |
    v
PostgreSQL
```

Future interfaces:

```text
Human UI -----------+
                    |
MCP / Agent API ----+--> Application use cases --> Domain rules --> Repositories --> PostgreSQL
                    |
Other integrations-+
```

All entry points must call the same application use cases. MCP must not bypass validation, authorization, transactions, or audit requirements.

## 3. Suggested repository layout

A monorepo is a reasonable default for a solo project because the frontend, backend, API contract, and docs evolve together. Revisit only if independent release cycles become necessary.

```text
/
├── AGENTS.md
├── SPEC.md
├── README.md
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── features/
│   │   ├── components/
│   │   └── lib/
│   └── package.json
├── backend/
│   ├── src/main/kotlin/.../
│   │   ├── projects/
│   │   ├── tasks/
│   │   ├── notes/
│   │   ├── tags/
│   │   ├── time/
│   │   ├── search/
│   │   └── shared/
│   └── src/main/resources/db/migration/
├── contracts/
│   └── openapi/
├── infra/
│   └── compose.yaml
└── docs/
    ├── adr/
    └── ...
```

This is a suggested shape, not a requirement to create empty folders immediately. Keep the actual structure aligned with implemented code.

## 4. Backend module boundaries

Each module owns its domain behavior, application use cases, persistence mapping, and HTTP adapter (or contributes to a shared API adapter if the codebase uses that convention).

Example conceptual structure:

```text
tasks/
  api/             # HTTP request/response DTOs and controller
  application/     # CreateTask, UpdateTask, CompleteTask use cases
  domain/          # Task, TaskStatus, invariants
  infrastructure/  # repository implementation and persistence mapping
```

Do not force this exact package layout if it creates unnecessary ceremony. The important rule is dependency direction and ownership.

Rules:
- A module owns its tables and repositories.
- Other modules use public application interfaces, not internal repositories.
- Shared code contains genuinely cross-cutting primitives only.
- Avoid circular module dependencies.
- Keep transaction boundaries around complete use cases.
- Use explicit mapping between API DTOs, domain models, and persistence models where useful.

## 5. Initial domain relationships

- Project has many Tasks.
- Project has many Notes.
- Task may have a parent Task.
- Task has many Tags; Tag may belong to many Tasks.
- Note has many Tags; Tag may belong to many Notes.
- TimeEntry may reference a Task and/or Project.
- ActiveTimer is unique per owner.
- Task and Note can be linked through explicit relation records if direct task-note association is needed. Add this when the workflow is implemented, rather than building a generic relation engine on day one.

Avoid duplicating project identity in unrelated records. A task may have a project reference; if both task and time entry have project references, define and validate consistency when both are supplied.

## 6. API design

- REST endpoints under `/api/v1`.
- Resource-oriented paths and explicit use-case operations.
- Request/response DTOs, never expose ORM entities.
- OpenAPI generated or maintained as part of the build.
- Pagination for lists; stable sort with a unique tie-breaker.
- Consistent Problem Details error format.
- Use idempotency keys for future operations where network retries could duplicate side effects (notably timer stop and agent writes).

Possible resource paths (illustrative, not a demand to implement all at once):

```text
GET    /api/v1/projects
POST   /api/v1/projects
GET    /api/v1/projects/{projectId}
PATCH  /api/v1/projects/{projectId}
POST   /api/v1/projects/{projectId}/archive

GET    /api/v1/tasks
POST   /api/v1/tasks
GET    /api/v1/tasks/{taskId}
PATCH  /api/v1/tasks/{taskId}
POST   /api/v1/tasks/{taskId}/complete

GET    /api/v1/notes
POST   /api/v1/notes
GET    /api/v1/notes/{noteId}
PATCH  /api/v1/notes/{noteId}

GET    /api/v1/time-entries
POST   /api/v1/time-entries
GET    /api/v1/timer/active
POST   /api/v1/timer/start
POST   /api/v1/timer/stop

GET    /api/v1/search?q=...
```

Prefer explicit commands for state transitions when they have domain rules; do not make every property writable through an unrestricted PATCH.

## 7. Frontend architecture

- Next.js App Router.
- Feature-oriented code organization.
- Shared design primitives for buttons, inputs, dialogs, menus, cards, navigation, and feedback.
- Typed API client in one place.
- Keep API data as server state; keep transient interaction state local unless it genuinely spans features.
- Forms should have consistent validation and error display.
- Avoid coupling components directly to backend persistence concepts.
- Responsive behavior is part of each feature, not a final styling pass.

## 8. Persistence and migrations

- PostgreSQL is authoritative.
- Flyway manages schema evolution.
- Hibernate/JPA schema generation must be disabled or validation-only outside disposable experiments.
- Migrations should be small and reviewed.
- Use constraints for invariants that the database can enforce.
- Index foreign keys and common filter/sort combinations based on observed queries.
- Add owner/account scoping before multi-user access is enabled.

## 9. Future hosting and authentication seam

The first version can run locally without production identity infrastructure. Keep the current user context behind a small abstraction so use cases do not depend on a hardcoded user ID.

Before internet exposure:
- introduce a real authentication mechanism;
- enforce owner scoping on every read and write;
- configure secure cookies/session handling or a properly validated token architecture;
- add CSRF protection where cookie-based authentication is used;
- configure HTTPS, secrets, backups, logging, rate limits, and monitoring;
- perform an authorization and threat-model review.

The future shared authentication service is not the same as shared application authorization. Each application must validate its own audience/client and enforce its own resource permissions. A login at App A must not automatically authorize access to App B.

## 10. Operational simplicity

Initially:
- one backend process;
- one frontend process;
- one PostgreSQL instance;
- Docker Compose for local database;
- no message broker;
- no cache unless measured need;
- no vector database until RAG is approved;
- no Kubernetes.

Keep deployment reproducible and document backup/restore before treating hosted data as durable.
