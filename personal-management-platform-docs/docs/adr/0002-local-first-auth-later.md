# ADR-0002: Local development first; production authentication later

- **Status:** Accepted
- **Date:** 2026-12-12
- **Decision owners:** Project owner

## Context

The immediate goal is to build and use the platform locally. A shared authentication service is a future idea intended to serve this and other applications. Building that service now would delay core product validation and introduce cross-application security decisions prematurely.

## Decision

Start with local-only development identity and keep identity lookup behind an abstraction. Do not expose the application publicly or store real sensitive data in a deployment without production authentication and resource-level authorization.

The future shared auth service remains a separate project. Each consuming application must have its own client/audience and authorization policy. Authentication in one application must not grant automatic access to another.

## Options considered

### Build shared authentication first
Deferred because it is not required to validate the personal management workflows.

### Hardcode a user ID throughout the domain
Rejected because it creates coupling and makes ownership migration harder.

### Local identity adapter behind an interface
Accepted as the smallest useful seam.

## Consequences

- Positive: core workflows can be developed locally.
- Positive: future identity integration has a defined boundary.
- Negative: local mode is not suitable for public deployment.
- Follow-up: add ownership columns and authorization tests before multi-user hosting.

## Revisit when

The application is ready for remote access or another application is ready to consume the shared identity service.
