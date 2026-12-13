# ADR-0001: Start with a modular monolith

- **Status:** Accepted
- **Date:** 2026-12-12
- **Decision owners:** Project owner

## Context

The product is initially a personal application maintained by one developer. It needs a frontend, backend, database, and later external agent interfaces. There is no demonstrated need for independent service deployment, distributed transactions, or separate scaling characteristics.

## Decision

Use one Kotlin/Spring Boot backend application organized into business modules, one PostgreSQL database, and a separate Next.js frontend. Keep module boundaries explicit and route all entry points through application use cases.

## Options considered

### Microservices
Rejected for the initial stage because they add deployment, networking, observability, authentication, and data-consistency costs without a current need.

### Unstructured monolith
Rejected because it can lead to tightly coupled features and make later API/agent integration harder.

### Modular monolith
Accepted because it keeps operations simple while preserving domain boundaries.

## Consequences

- Positive: simple local development, deployment, transactions, and testing.
- Positive: future MCP/API adapters can reuse application services.
- Negative: module boundaries require discipline inside one codebase.
- Follow-up: add architecture tests or dependency rules if boundaries begin to erode.

## Revisit when

A module has materially different scaling, reliability, deployment, or ownership requirements that cannot be handled cleanly within the monolith.
