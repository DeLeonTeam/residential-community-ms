# 2. Monorepo structure

- **Status:** Accepted
- **Date:** 2026-12-01

## Context

The residential community management system consists of a backend API, a web frontend,
a future mobile app, and cloud infrastructure. These evolve together and share contracts.

## Decision

Use a single repository with the following layout:

| Path | Contents |
|------|----------|
| `src/api/` | .NET 10 Web API + xUnit tests (`ResidentialCommunity.sln`) |
| `src/web/` | Angular workspace |
| `src/mobile/` | Future Flutter app |
| `docs/adr/` | Architecture Decision Records |
| `infra/` | Azure IaC (App Service, Static Web Apps, Azure Database for PostgreSQL) |
| `docker-compose.yml` | Local PostgreSQL 17 for development and integration tests |

PostgreSQL 17 is used locally to match the target Azure Database for PostgreSQL version.

## Consequences

- Cross-cutting changes (API + client) can land in a single PR.
- CI pipelines must use path filters to build only affected apps.
