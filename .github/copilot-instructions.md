# Copilot Instructions — Residential Community Management System

These instructions apply to every Copilot agent and contributor working in this repository.
They define where truth lives, how domain concepts are named, what agents may do autonomously,
and how changes must be verified before a pull request is opened.

Repository layout (see [ADR 0002](../docs/adr/0002-monorepo-structure.md)):

| Path | Contents |
| :--- | :--- |
| `src/api/` | .NET 10 Web API + xUnit tests (`ResidentialCommunity.sln`), EF Core + PostgreSQL |
| `src/web/` | Angular workspace |
| `src/mobile/` | Future Flutter app |
| `docs/` | Functional specification and ADRs |
| `infra/` | Azure infrastructure as code |

---

## 1. Single Source of Truth Map

Each kind of information has exactly one authoritative home. Do not duplicate it elsewhere;
link to it instead. When sources conflict, the authoritative location below wins.

| Information | Authoritative source | Agent rules |
| :--- | :--- | :--- |
| **Requirements** (features, bugs, acceptance criteria) | GitHub Issues | Every PR must reference the issue it implements (`Closes #<n>`). Do not implement behavior that is not described in an issue or in [`docs/specification.md`](../docs/specification.md). If a requirement is ambiguous, comment on the issue instead of guessing. |
| **Architectural decisions** | [`docs/adr/`](../docs/adr/) and the PRs that introduce them | New architectural choices (frameworks, data stores, auth model, hosting, project structure) require a new ADR using [`docs/adr/template.md`](../docs/adr/template.md), merged via PR. Never contradict an `Accepted` ADR; propose a superseding ADR instead. |
| **Validation rules and conventions** | `.github/copilot-instructions.md` (this file) | Naming, autonomy, and verification rules live here only. Changes to this file require human review. |
| **Execution results** (builds, tests, deployments) | GitHub Actions logs and artifacts | Treat Actions runs as the record of whether code builds, passes tests, and deploys. Do not claim a check passed without a corresponding local run or Actions result; link the run when reporting. |

The canonical domain vocabulary comes from [`docs/specification.md`](../docs/specification.md)
and is enforced by Section 2.

---

## 2. Domain Naming Contract

All entity, role, status, and field names in [`docs/specification.md`](../docs/specification.md)
are the **canonical English identifiers**. They must be used verbatim (adjusted only for the
casing convention of each layer) in C# classes, EF Core tables/columns, API contracts, and
Angular models.

### 2.1 Rules

1. **No synonyms, translations, or abbreviations.** Use `Property`, not `Unit`/`Apartment`/`House`;
   `Fee`, not `Charge`/`Dues`; `SupportTicket`, not `Incident`/`Issue`/`Request`; `Visitor`, not
   `Guest`; `Bylaws`, not `Rules`/`Regulations`; `Announcement`, not `Notice`/`Post`.
2. **Multi-word names are joined without separators** and cased per layer
   (`Support Ticket` → `SupportTicket` / `supportTicket`; `Is Owner` → `IsOwner` / `isOwner`).
3. **Casing per layer:**
   - **C#** (classes, properties, enum members): `PascalCase`.
   - **EF Core / PostgreSQL**: table name = the exact singular entity class name (e.g. `Property`,
     `SupportTicket`, `Bylaws`), configured explicitly with `ToTable("<Entity>")`; column name =
     the exact C# property name. Do not let conventions pluralize or rename tables.
   - **API JSON contracts and Angular models** (interfaces/types in `src/web`): `camelCase`
     properties; type/interface names in `PascalCase` matching the C# entity.
4. **Enum values** keep the spec's words, joined per rule 2. In JSON they are serialized as the
   C# member name string (not integers) so the Flutter client can share the contract.
5. **New domain concepts** not present in the specification must first be added to
   `docs/specification.md` via an issue/PR. Do not invent entities or fields in code.
6. Technical fields not in the spec (e.g. `Id`, `CreatedAt`, `UpdatedAt`) are allowed;
   foreign keys must be named `<Entity>Id` (e.g. `CommunityId`, `PropertyId`).

### 2.2 Entities

| Spec name | C# class | EF Core table | Angular model |
| :--- | :--- | :--- | :--- |
| `User` | `User` | `User` | `User` |
| `Community` | `Community` | `Community` | `Community` |
| `Property` | `Property` | `Property` | `Property` |
| `Amenity` | `Amenity` | `Amenity` | `Amenity` |
| `Fee` | `Fee` | `Fee` | `Fee` |
| `Bylaws` | `Bylaws` | `Bylaws` | `Bylaws` |
| `Support Ticket` | `SupportTicket` | `SupportTicket` | `SupportTicket` |
| `Payment` | `Payment` | `Payment` | `Payment` |
| `Announcement` | `Announcement` | `Announcement` | `Announcement` |
| `Visitor` | `Visitor` | `Visitor` | `Visitor` |

### 2.3 `User` fields

| Spec field | C# property / EF column | Angular / JSON property | Type |
| :--- | :--- | :--- | :--- |
| `email` | `Email` | `email` | `string`, required, unique |
| `fullname` | `Fullname` | `fullname` | `string`, required |
| `role` | `Role` | `role` | `Role` enum, required |
| `phone` | `Phone` | `phone` | `string`, required |
| `photo` | `Photo` | `photo` | `string?` (URL), optional |
| `Tier` | `Tier` | `tier` | `Tier?` enum; required only when `Role == CommunityAdmin` |
| `Is Owner` | `IsOwner` | `isOwner` | `bool` |

> The specification also mentions a "username" (§4.2, §7.2) that is not in the `User`
> attribute table. Do not add a `Username` field until the specification is clarified via an issue.

### 2.4 Enumerations

| Enum (C# / TS type) | Spec values | C# members / JSON strings |
| :--- | :--- | :--- |
| `Role` | `Resident`, `Community Staff`, `Community Admin`, `Super Admin` | `Resident`, `CommunityStaff`, `CommunityAdmin`, `SuperAdmin` |
| `Tier` | `Free`, `Plus`, `Pro` | `Free`, `Plus`, `Pro` |
| `SupportTicketStatus` | `Open` *(default)*, `In Progress`, `Resolved`, `Closed` | `Open`, `InProgress`, `Resolved`, `Closed` |
| `PaymentStatus` | `Pending Validation`, `Validated` | `PendingValidation`, `Validated` |

---

## 3. Risk-Based Autonomy Policy

Agents act according to the highest-risk tier touched by a change. If a change spans tiers,
the strictest tier applies to the whole change.

| Tier | Scope | What agents may do | What agents must not do |
| :--- | :--- | :--- | :--- |
| **1. Read-only** | Triage and analysis: reading code, issues, PRs, ADRs, Actions logs; summarizing; labeling suggestions; root-cause analysis | Read anything in the repository and its GitHub metadata; post analysis as issue/PR comments when asked | Modify files, push commits, create branches, or change issue/PR state |
| **2. Propose-only (branch + PR)** | Application code and tests in `src/api/` and `src/web/` (excluding Tier 3 areas), documentation in `docs/`, new ADR proposals | Create a feature branch, commit changes, run the verification commands (Section 4), and open a PR linked to its issue for human review | Push to `main`, merge their own PRs, bypass or disable checks, or force-push shared branches |
| **3. Human-authorized** | `.github/workflows/` (CI/CD), authentication/authorization and RBAC (Bearer tokens, OAuth providers, roles, `Tier` gating, staff permissions), EF Core database migrations (including the initial `Super Admin` seed), Azure deployments and `infra/` | Act **only** after explicit written approval from a human maintainer on the issue/PR for that specific change; then follow Tier 2 (branch + PR) | Make any change, generate migrations, alter secrets, or trigger deployments without that approval |

Additional rules for all tiers:

- Never commit secrets; use `.env` (git-ignored, see `.env.example`) locally and GitHub/Azure secrets in CI.
- `.github/copilot-instructions.md` itself is Tier 3.
- When uncertain which tier applies, treat the change as the higher tier and ask.

---

## 4. Verification Commands

Before opening or updating a PR, agents must run all of the following locally from the
repository root and confirm each succeeds. Report the results in the PR description.
A failing command blocks the PR; do not skip, disable, or weaken tests or lint rules to make it pass.

### Backend (`src/api`)

```bash
dotnet build src/api/ResidentialCommunity.sln
dotnet test src/api/ResidentialCommunity.sln
```

### Web frontend (`src/web`)

```bash
cd src/web
npm ci
npm run lint
npm test -- --watch=false
```

Notes:

- `npm ci` is only required when `node_modules` is missing or `package-lock.json` changed.
- `npm run lint` requires a `lint` script in `src/web/package.json` (e.g. via `ng add angular-eslint`).
  If it is not yet configured, state that explicitly in the PR rather than claiming lint passed.
- Integration tests that need PostgreSQL use the local database from `docker-compose.yml`
  (`docker compose up -d`).
- CI in GitHub Actions is the final authority (Section 1); local runs do not replace it.
