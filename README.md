# Residential Community Management System

Monorepo for the residential community management platform.

## Structure

| Path | Description |
|------|-------------|
| [`src/api/`](src/api) | .NET 10 Web API and xUnit tests (`ResidentialCommunity.sln`) |
| [`src/web/`](src/web) | Angular web app |
| [`src/mobile/`](src/mobile) | Future Flutter mobile app (placeholder) |
| [`docs/adr/`](docs/adr) | Architecture Decision Records |
| [`infra/`](infra) | Azure IaC (App Service, Static Web Apps, PostgreSQL) — placeholder |
| [`docker-compose.yml`](docker-compose.yml) | Local PostgreSQL 17 |

## Prerequisites

- .NET SDK 10
- Node.js 22+ and npm
- Docker

## Getting started

```bash
# Database (optionally copy .env.example to .env to override defaults)
docker compose up -d

# API
dotnet build src/api/ResidentialCommunity.sln
dotnet test src/api/ResidentialCommunity.sln
dotnet run --project src/api/src/ResidentialCommunity.Api

# Web
cd src/web && npm install && npm start
```

Default local connection string:
`Host=localhost;Port=5432;Database=residential_community;Username=postgres;Password=postgres`
