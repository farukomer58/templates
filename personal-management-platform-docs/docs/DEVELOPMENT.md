# Development Guide

This guide defines what the repository must document as it is scaffolded. Replace placeholders with exact, verified commands once the actual project structure and package scripts exist. Do not invent commands and claim they work.

## 1. Prerequisites

Record and pin:
- Java toolchain version compatible with the selected Kotlin/Spring Boot version.
- Node.js LTS version.
- Package manager and version.
- Docker Engine/Desktop and Compose.
- PostgreSQL version (normally supplied through Compose).

Use a version manager or toolchain configuration where practical.

## 2. Local configuration

- Provide `.env.example` with placeholder values.
- Keep populated `.env` files out of version control.
- Validate required settings at startup.
- Document frontend and backend base URLs and database connection settings.
- Never put server secrets in frontend-exposed environment variables.

## 3. Local services

The initial local environment should require only PostgreSQL in Docker Compose. Frontend and backend can run as local development processes.

Document:
- start database;
- run Flyway migrations (or start backend if migrations run at startup);
- start backend;
- start frontend;
- stop services;
- reset local database (with a clear warning that this deletes local data).

## 4. Required scripts/commands

As implementation proceeds, provide stable root-level commands or clearly documented equivalents for:

| Purpose | Expected capability |
|---|---|
| Setup | Install pinned dependencies |
| Dev | Start frontend and backend |
| DB up/down | Start/stop PostgreSQL |
| Migration | Apply and inspect Flyway migrations |
| Format | Format all supported source files |
| Format check | Verify formatting without modifying files |
| Lint | Run frontend/backend static checks |
| Type check | TypeScript validation |
| Test | Run fast unit tests |
| Integration test | Run tests against PostgreSQL |
| E2E | Run critical browser workflows |
| Build | Build production frontend and backend |

Exact command names are a repository decision. Keep them stable once CI and agent workflows depend on them.

## 5. Branch and change practices

- Keep changes focused.
- Use descriptive commit messages.
- Include migrations and tests with the feature that requires them.
- Do not commit generated build output unless explicitly required.
- Review dependency changes and lockfile diffs.
- Update docs with behavior and configuration changes.

## 6. Troubleshooting

Add verified guidance for:
- database port already in use;
- failed Flyway migration;
- missing environment variables;
- dependency/toolchain mismatch;
- frontend cannot reach backend;
- stale generated API types;
- integration-test container startup failures.

## 7. Agent harness

A future agent harness should provide:
- deterministic setup and test commands;
- repository instructions (`AGENTS.md`);
- stable fixtures and synthetic seed data;
- explicit task acceptance criteria;
- restricted secrets and network access;
- tool permissions appropriate to the task;
- a clean working tree check;
- machine-readable test/build results where practical.

Do not give an agent production credentials by default. Local development access should be isolated and disposable.
