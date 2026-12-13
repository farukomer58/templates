# Personal Management Platform — Product Specification

**Status:** Draft for implementation planning  
**Version:** 0.1  
**Last updated:** 2026-12-12

## 1. Product vision

Build a personal management platform that gives one person a flexible place to organize work, projects, tasks, notes, ideas, time, and knowledge. The platform must be useful as a conventional web application first and expose stable, permission-aware interfaces so AI agents can become first-class collaborators later.

This is not intended to be a JIRA clone, a generic no-code builder, or an AI chatbot with a database attached. It should provide a small set of coherent primitives that can be combined into useful workflows.

## 2. Product principles

1. **Personal-first:** optimize for one person's daily use before adding teams, organizations, sharing, or enterprise workflows.
2. **Useful before configurable:** provide sensible defaults. Customization must solve a real organizational need, not become a product of its own.
3. **One source of truth:** tasks, notes, projects, and time records should have clear identities and relationships. Avoid duplicated copies of the same information.
4. **Composable primitives:** projects, tasks, notes, tags, links, and time entries should work together.
5. **Human- and agent-operable:** UI actions and future API/MCP actions should use the same domain rules and authorization.
6. **Local-first development, not premature distributed architecture:** start locally with a modular monolith. Preserve a clear path to hosted deployment.
7. **Portable data:** use documented formats and provide export/backup capabilities before depending on proprietary features.
8. **Progressive complexity:** ship a small reliable core and add capabilities only when a real workflow requires them.

## 3. Goals

- Manage multiple personal and professional projects from one application.
- Capture quick thoughts and turn them into actionable tasks or project work.
- Create, edit, organize, search, filter, and archive tasks and notes.
- View work in more than one useful representation (initially list and board).
- Track time against tasks and projects.
- Relate notes, tasks, projects, and time entries.
- Customize a small number of useful fields and views without requiring code changes.
- Make the application responsive and usable on mobile.
- Establish deterministic development, test, and agent workflows.
- Prepare a stable backend contract for future integrations and AI agents.
- Keep future authentication, hosting, MCP, and RAG possible without implementing them prematurely.

## 4. Non-goals for the initial release

- Multi-user collaboration, invitations, comments, mentions, and shared workspaces.
- Public profiles, social features, chat, or team messaging.
- Billing, subscriptions, marketplace, or plugin ecosystem.
- Full JIRA feature parity: sprints, epics, complex workflows, release management, story points, and enterprise permissions.
- Full Notion-style arbitrary page builder or spreadsheet/database builder.
- Autonomous AI agents, model hosting, vector database, embeddings, or RAG pipeline.
- Native mobile applications.
- Microservices, event sourcing, CQRS, Kubernetes, or a distributed job platform.
- Real-time multi-user collaboration.
- Calendar synchronization and email integrations.

These may be reconsidered when a concrete use case justifies them.

## 5. Target user and primary workflows

### Primary user
A single person managing personal goals, learning, professional work, side projects, notes, and recurring responsibilities.

### Core workflows
1. Capture an idea quickly without deciding where it belongs.
2. Review an inbox and convert captured items into tasks or notes.
3. Create a project and organize its tasks.
4. Move tasks through a simple workflow.
5. Write notes and link them to projects or tasks.
6. Start and stop a timer for a task; review recorded time.
7. Search across the information stored in the platform.
8. Switch between projects and see relevant work.
9. Review a dashboard showing useful current information.
10. Later, ask an AI agent to find information or perform a permitted action, with traceable results.

## 6. Information architecture

Use a persistent application shell with:
- **Home:** overview and personal dashboard.
- **Inbox:** uncategorized captures and items needing triage.
- **Projects:** project list and project workspaces.
- **Tasks:** global task list and saved views.
- **Notes:** searchable notes and knowledge.
- **Time:** time entries and summaries.
- **Settings:** preferences and manageable configuration.

Navigation must adapt to smaller screens. On mobile, use a compact navigation pattern and keep primary actions reachable. Do not simply shrink the desktop sidebar.

### Project workspace
A project is a container for related work, not a separate application. A project page may expose tabs or views for:
- Overview
- Tasks
- Notes
- Time

Do not create a separate data model for each project view.

## 7. Functional requirements

Priority labels: **P0** required for the first usable release; **P1** valuable next; **P2** later.

### 7.1 Application shell and dashboard

**P0**
- Responsive layout with navigation, page title, content region, and a consistent primary-action location.
- Dashboard with useful summaries: open tasks, overdue tasks, recently updated notes/projects, and recent time entries.
- Empty states explain what the user can do next.
- Loading, error, and success states are defined.
- Layout works at narrow mobile widths, tablet, and desktop.

**P1**
- User-configurable dashboard widgets and ordering.
- Saved dashboard layouts.

### 7.2 Projects

**P0**
- Create, read, update, archive, and restore projects.
- Project fields: name, description, status, color (optional), created/updated timestamps.
- Project status starts with a small fixed set such as `ACTIVE`, `ON_HOLD`, `COMPLETED`, `ARCHIVED`.
- Project detail shows related tasks, notes, and time totals.
- Projects can be searched and filtered.

**P1**
- Project-specific custom fields.
- Project templates only if repeated workflows demonstrate a need.

### 7.3 Tasks

**P0**
- Create, read, update, complete/reopen, and archive tasks.
- Task fields: title, description, status, priority, optional due date, optional start date, optional estimate, optional project, optional parent task, tags, created/updated timestamps.
- Initial statuses: `INBOX`, `TODO`, `IN_PROGRESS`, `DONE`, `CANCELLED`. Keep status configuration simple and avoid arbitrary workflow engines initially.
- Initial priorities: `LOW`, `MEDIUM`, `HIGH`, `URGENT`.
- Support subtasks with one parent-child level initially; avoid unlimited nesting until needed.
- Filter by project, status, priority, due date, and tag.
- Sort by due date, priority, created date, and updated date.
- Board view groups tasks by status; list view supports sorting and filtering.
- Changing status in a board updates the same task record as the list view.
- Tasks can be linked to notes and time entries.

**P1**
- Recurring tasks with explicit recurrence rules and predictable next-occurrence behavior.
- Dependencies between tasks, only if a real workflow requires them.
- Saved task views.

### 7.4 Inbox and capture

**P0**
- Quick capture creates an inbox item without requiring project, priority, or due date.
- An inbox item can be converted into a task or note without losing its content.
- Triage can assign a project, tags, status, or due date.
- Capture should be available from the main application shell.

**P1**
- Keyboard shortcut for quick capture.
- Browser share target or external capture endpoint.

### 7.5 Notes

**P0**
- Create, edit, view, archive, and search notes.
- Note fields: title, body, format, optional project, tags, created/updated timestamps.
- Use Markdown as the initial portable content format.
- Autosave must have clear saving/saved/error feedback; do not silently discard unsaved changes.
- Notes can link to projects and tasks.
- Search title and body text.
- Preserve content safely when editing; support a deliberate save/retry path.

**P1**
- Backlinks and a simple related-items panel.
- Note templates, only after recurring note patterns emerge.
- Attachments, after storage and security design is defined.

### 7.6 Tags and relationships

**P0**
- Tags can be attached to tasks and notes.
- Tags have a unique normalized name within the personal account boundary.
- A task or note may have multiple tags.
- Relationships must be explicit and queryable; avoid storing important relationships only as text in Markdown.

**P1**
- Generic user-defined relations between supported entity types, if specific relationships prove insufficient.

### 7.7 Time tracking

**P0**
- Start and stop a timer for an optional task and project.
- Only one active timer per user at a time.
- A timer must survive page refresh and application restart.
- Stopping a timer creates a persisted time entry with start, end, duration, optional task/project, and description.
- Allow manual creation and editing of time entries.
- Prevent negative durations and invalid timestamps.
- Show time totals by task and project.
- Store timestamps consistently (UTC instants); render in the user's local timezone.

**P1**
- Weekly summaries and export.
- Configurable rounding, disabled by default.

### 7.8 Search

**P0**
- Global search across project names, task titles/descriptions, and note titles/bodies.
- Search results identify entity type and link to the correct detail page.
- Search is permission-scoped, even in a single-user local deployment.
- Empty and no-result states are clear.

**P1**
- Filters and ranking improvements.
- Full-text search engine only if PostgreSQL search is insufficient.

### 7.9 Customization

**P0**
- User preferences for theme and timezone (or a clear system default).
- Optional project color.
- Basic filters and sort options.

**P1**
- Custom fields for tasks and projects with a deliberately small supported type set.
- Saved views (name, entity type, filters, sort, display mode).
- User-configurable status labels only after migration and validation rules are designed.

**Guardrail:** Do not build a generic form builder, workflow engine, arbitrary schema designer, or drag-and-drop page builder in the initial release.

### 7.10 AI and external interfaces — future scope

**P1/P2; not part of the initial release**
- A versioned application API that exposes domain operations.
- MCP server exposing a curated set of tools and resources.
- Agent identity distinct from human identity.
- Explicit scopes/permissions, such as read-only, task-write, note-write.
- Human approval for destructive or broad-impact operations.
- Audit log recording actor, action, target, timestamp, and outcome.
- Idempotency for retryable write operations.
- RAG over notes and other explicitly eligible content, with source references and access checks.
- Agent-created content marked with provenance (agent, model/tool metadata where available, and timestamp).
- Agent operations must call the same application services as the UI; no direct database writes.

Potential initial MCP tools:
- `search_items`
- `get_project`
- `get_task`
- `create_task`
- `update_task`
- `create_note`
- `append_note_content` (only if append semantics are unambiguous)
- `start_timer`
- `stop_timer`

Do not expose unrestricted SQL, arbitrary filesystem access, or a generic “execute anything” tool.

## 8. UX and accessibility requirements

- Mobile-first responsive behavior; test at approximately 360px, 768px, and 1280px widths.
- Core actions are usable with touch and keyboard.
- Visible focus states and semantic headings/labels.
- Inputs have labels and useful validation messages.
- Do not communicate status by color alone.
- Confirm destructive actions; prefer archive/restore over permanent deletion.
- Avoid modal-heavy flows. Use inline editing or focused dialogs where appropriate.
- Use consistent spacing, typography, controls, and interaction patterns.
- Keep information density purposeful; secondary metadata should not overpower primary content.
- Respect reduced-motion preferences.
- Meet WCAG 2.2 AA as a target, with automated checks supplemented by manual keyboard and screen-reader testing.

## 9. Technical direction

### Initial stack
- Frontend: Next.js (App Router) with TypeScript.
- Backend: Kotlin + Spring Boot.
- Database: PostgreSQL.
- Database migrations: Flyway.
- API: REST with OpenAPI documentation.
- Local development: Docker Compose for PostgreSQL; frontend and backend may run locally.
- Tests: frontend unit/component and browser tests; backend unit, integration, and API tests.

### Architecture
Use a **modular monolith**:
- One backend deployment.
- One relational database.
- Modules grouped by business capability.
- Clear module boundaries and application-service interfaces.
- No cross-module direct repository access.
- No microservices until a measurable operational or organizational need exists.

Suggested backend modules:
- `projects`
- `tasks`
- `notes`
- `time`
- `tags`
- `search`
- `identity` (local development identity only; future external auth integration)
- `audit` (introduce when agent or multi-actor writes are added)

Suggested frontend feature areas mirror the domain capabilities, while sharing design-system components and API client code.

### Data and persistence
- PostgreSQL is the source of truth.
- Use Flyway migrations; production schema changes must not rely on ORM auto-DDL.
- Use UUID identifiers.
- Use `created_at` and `updated_at` consistently.
- Use explicit foreign keys and indexes based on query patterns.
- Define deletion/archive behavior per relationship.
- Store instants in UTC; use `timestamptz`.
- Validate at API boundaries and enforce invariants in application/domain logic.

### API conventions
- Version public integration contracts, for example `/api/v1`.
- Use consistent error responses (Problem Details/RFC 9457 style).
- Validate request payloads and return field-level errors where appropriate.
- Use pagination for potentially unbounded lists.
- Use stable sorting with a deterministic tie-breaker.
- Document endpoints with OpenAPI.
- Do not expose persistence entities as API contracts.

### Future authentication
Initial local mode may use a development-only local identity. Do not hardcode a future production user ID into domain logic.

When hosted authentication is introduced:
- Every user-owned row must have an explicit owner/account boundary.
- Every query and write must enforce that boundary in the application layer; consider PostgreSQL row-level security as defense in depth, not the only control.
- The future shared authentication service is a separate project and integration, not a reason to prematurely build a distributed identity platform.
- Authentication establishes identity; authorization decides what that identity can do.
- A user authenticated in one application must not automatically gain access to another application.
- Each application must have its own audience/client registration, scopes/permissions, and authorization policy. Cross-app access must be explicitly granted.
- Keep the shared-auth-service note in the roadmap/ADR; do not implement it in the initial release.

## 10. Core domain model (initial)

### Project
- `id`
- `name`
- `description`
- `status`
- `color` (nullable)
- `created_at`
- `updated_at`
- `archived_at` (nullable)

### Task
- `id`
- `project_id` (nullable)
- `parent_task_id` (nullable)
- `title`
- `description` (nullable)
- `status`
- `priority`
- `start_date` (nullable)
- `due_date` (nullable)
- `estimate_minutes` (nullable)
- `completed_at` (nullable)
- `created_at`
- `updated_at`
- `archived_at` (nullable)

### Note
- `id`
- `project_id` (nullable)
- `title`
- `content_markdown`
- `created_at`
- `updated_at`
- `archived_at` (nullable)

### Tag and associations
- `Tag(id, name, normalized_name, created_at)`
- `TaskTag(task_id, tag_id)`
- `NoteTag(note_id, tag_id)`

### TimeEntry
- `id`
- `task_id` (nullable)
- `project_id` (nullable)
- `description` (nullable)
- `started_at`
- `ended_at`
- `duration_seconds` (derived or validated)
- `created_at`
- `updated_at`

### ActiveTimer
Represent active timer state explicitly. Enforce at most one active timer per owner. Store `started_at`, optional task/project, and optional description. Stopping it creates a TimeEntry atomically.

### Future ownership
Add `owner_id` (or an equivalent account boundary) to all user-owned aggregates before multi-user hosting. For local single-user development, isolate identity behind an interface so ownership can be introduced without rewriting domain behavior. Do not pretend a hardcoded local identity is production authentication.

## 11. Security and privacy

- Bind to localhost in local development unless remote access is intentionally configured.
- Never commit secrets, credentials, tokens, private notes, or real user data.
- Use environment variables for local configuration and provide `.env.example` with placeholders only.
- Validate and normalize all user input.
- Use parameterized database access.
- Render Markdown safely; sanitize or disable raw HTML.
- Protect against XSS, CSRF, SSRF, injection, insecure direct object references, and mass assignment as applicable to the chosen auth/session architecture.
- Apply least privilege to database and integration credentials.
- Keep sensitive content out of logs.
- Backups and exports must be handled deliberately.
- AI access must be opt-in, scoped, logged, and revocable. Never assume all notes are eligible for model processing.

## 12. Determinism and agent-readiness

The application and its development workflow must be predictable.

- Pin runtime and dependency versions; commit lockfiles.
- Provide one documented command for local startup and one for the full test suite.
- Use deterministic fixtures and test data.
- Avoid tests that depend on wall-clock timing, random IDs, external network services, or execution order.
- Inject `Clock` into time-sensitive backend logic.
- Use fixed clocks in tests.
- Use stable sort order for all paginated queries.
- Use fixed timezone/locale in tests.
- Control random seeds where randomness is required.
- Mock external services at boundaries; do not mock the database in repository integration tests.
- Use Testcontainers or an equivalent real PostgreSQL test environment for persistence integration tests.
- Agent tasks must begin with repository instructions, inspect current architecture, make a plan for non-trivial changes, implement the smallest coherent change, run the prescribed checks, and report files changed and checks run.
- Agents must not silently change scope, dependencies, schemas, API contracts, or security assumptions.

## 13. Acceptance criteria for first usable release

A release is acceptable when:

1. The application starts locally using documented instructions.
2. PostgreSQL schema is created/updated by Flyway migrations.
3. A user can create, edit, archive, and view projects.
4. A user can create, edit, complete, filter, and view tasks.
5. A task can be associated with a project and tags.
6. A user can create, edit, search, and archive Markdown notes.
7. A note can be associated with a project and tags.
8. A user can start and stop a timer; the active timer survives refresh/restart.
9. Stopping a timer creates exactly one time entry, including under retry conditions.
10. Project detail shows related tasks, notes, and recorded time.
11. Global search returns relevant projects, tasks, and notes.
12. Board and list views operate on the same task data.
13. Core workflows are usable at mobile, tablet, and desktop widths.
14. Validation errors are meaningful and do not expose stack traces.
15. Backend unit and integration tests pass against PostgreSQL.
16. Frontend tests and critical browser workflows pass.
17. No secrets are committed; `.env.example` is safe to share.
18. The README documents setup, configuration, migration, tests, and troubleshooting.
19. OpenAPI documentation is available for the API.
20. No AI, MCP, RAG, or production authentication capability is claimed unless actually implemented and tested.

## 14. Delivery phases

### Phase 0 — Foundation
Repository structure, local setup, architecture boundaries, CI, linting, formatting, migrations, test harnesses, design tokens, responsive shell.

### Phase 1 — Core organization
Projects, tasks, inbox, tags, list and board views.

### Phase 2 — Knowledge and time
Notes, relationships, global search, timer, time entries, project summaries.

### Phase 3 — Personalization
Saved views, limited custom fields, dashboard configuration, keyboard shortcuts.

### Phase 4 — Hosted application
Production authentication, ownership enforcement, deployment, backups, observability, security review.

### Phase 5 — Agent integration
Versioned API hardening, agent identities/scopes, audit log, MCP server, approval policies, idempotency.

### Phase 6 — Retrieval and intelligence
RAG only after content permissions, indexing lifecycle, source citations, deletion/re-index behavior, and evaluation tests are specified.

## 15. Open decisions

Resolve these before the relevant implementation phase; do not block the core foundation on them:
- Monorepo versus separate frontend/backend repositories.
- Exact rich-text editing experience; Markdown is the portable baseline.
- Whether tasks need recurring schedules.
- Which custom fields are genuinely required.
- Whether a separate inbox entity is needed or an `INBOX` task state is sufficient.
- Production hosting provider and backup retention.
- Authentication protocol and shared-auth-service contract.
- MCP transport and deployment model.
- Which note/project content may be indexed by RAG.
