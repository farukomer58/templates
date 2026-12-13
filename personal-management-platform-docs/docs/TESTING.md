# Testing and Determinism

## 1. Goals

Tests must be repeatable, fast enough to run frequently, and capable of catching regressions in business behavior. A green test suite must mean the same thing on a developer machine and in CI.

## 2. Test layers

### Backend
1. **Domain/unit tests:** status transitions, validation rules, timer calculations, recurrence rules if added.
2. **Application tests:** use-case behavior, transaction orchestration, authorization decisions.
3. **Repository integration tests:** real PostgreSQL, constraints, queries, migrations.
4. **API tests:** request validation, response shape, status codes, error contract, authorization.
5. **Architecture tests:** module dependency boundaries where practical.

### Frontend
1. **Unit tests:** pure formatting, sorting, filtering, mapping, and validation functions.
2. **Component tests:** forms, menus, dialogs, task status changes, timer controls, empty/error states.
3. **Browser tests:** critical end-to-end user workflows using a real browser.
4. **Accessibility checks:** automated checks plus manual keyboard review.

### Contract tests
- Validate generated/maintained OpenAPI.
- Detect unintended API breaking changes.
- Keep frontend API types aligned with backend contracts.

## 3. Critical end-to-end scenarios

At minimum, automate these workflows:

1. Create a project.
2. Create a task in that project.
3. Update task status from list and board; verify both show the same state.
4. Add a tag and filter tasks by it.
5. Create a Markdown note and associate it with the project.
6. Search for a phrase in a note and open the result.
7. Start a timer for a task, refresh the page, and verify it remains active.
8. Stop the timer and verify exactly one time entry exists.
9. Archive a project or task and verify it no longer appears in default active views.
10. Verify the primary workflows at a mobile viewport.

## 4. Determinism rules

- Inject a `Clock` into backend code that reads current time.
- Use a fixed clock in tests; do not sleep to wait for time to pass.
- Use fixed UUIDs in fixtures when useful.
- Use deterministic fixture data and clean test state between tests.
- Do not depend on test execution order.
- Set timezone and locale explicitly in tests.
- Use stable sorting, including a unique tie-breaker such as ID.
- Avoid external network calls in ordinary test suites.
- Stub external services at their boundary.
- Use real PostgreSQL for persistence integration tests; an in-memory database is not a substitute for PostgreSQL behavior.
- Control random seeds if randomness is part of a feature.
- Do not assert fragile implementation details when observable behavior is sufficient.

## 5. Timer-specific test matrix

- Start timer with no task.
- Start timer with a task.
- Reject or explicitly handle a second active timer.
- Stop timer and persist correct start/end/duration.
- Reject stop when no timer is active.
- Active timer survives application restart because its state is persisted.
- Concurrent start requests cannot create two active timers.
- Retry of a stop request does not create duplicate entries (when idempotency is implemented).
- Boundary cases: zero/negative duration, timezone display, daylight-saving transitions.

## 6. Database and migration tests

- Start a clean PostgreSQL instance.
- Apply all Flyway migrations.
- Verify schema validation.
- Test important foreign keys, uniqueness constraints, and deletion/archive behavior.
- Test upgrade from the immediately previous migration state.
- Never edit a migration that has already been applied in a shared environment.

## 7. Test data

Use factories/builders for readable fixtures, but avoid opaque magic defaults. Each test should make relevant data explicit.

Do not use production exports or real personal notes as test fixtures. Keep fixture data synthetic.

## 8. Quality gates

The exact commands must be added to `docs/DEVELOPMENT.md` and CI when the repository is scaffolded. The intended gates are:

- format check;
- lint;
- frontend type check;
- backend compilation;
- backend unit tests;
- backend PostgreSQL integration tests;
- frontend unit/component tests;
- browser tests for critical flows;
- production build.

A change is not complete if a relevant gate fails. If a gate cannot run, report why and what remains unverified.

## 9. Test pyramid and balance

Keep most tests at unit/application level, a meaningful number at database/API integration level, and a small set of high-value browser tests. Do not attempt to validate every edge case through slow end-to-end tests.
