# Personal Management Platform

A personal workspace for projects, tasks, notes, ideas, and time tracking, designed to become safely operable by AI agents through explicit APIs in a later phase.

## Documentation

- [`SPEC.md`](SPEC.md) — product scope, requirements, domain model, acceptance criteria, phases.
- [`AGENTS.md`](AGENTS.md) — instructions for AI coding agents.
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — technical architecture and module boundaries.
- [`docs/TESTING.md`](docs/TESTING.md) — deterministic testing strategy and quality gates.
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — phased implementation plan.
- [`docs/SECURITY.md`](docs/SECURITY.md) — security and privacy baseline.
- [`docs/AI_INTEGRATION.md`](docs/AI_INTEGRATION.md) — future API, MCP, agent, and RAG design constraints.
- [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md) — local development and repository conventions.
- [`docs/adr/`](docs/adr/) — architecture decision records.

## Current status

This documentation defines the intended product and engineering baseline. It does not imply that the application, authentication, MCP server, or RAG functionality has already been implemented.

## First implementation milestone

Create the repository foundation and prove the local development loop:
1. Frontend and backend start locally.
2. PostgreSQL starts through Docker Compose.
3. Flyway applies migrations.
4. A health endpoint responds.
5. CI runs formatting, linting, tests, and builds.
6. A responsive application shell is available.
7. Documentation matches the actual commands and repository layout.

See `SPEC.md` for the full acceptance criteria.
