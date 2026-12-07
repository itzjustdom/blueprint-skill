# Templates

Leave out sections that don't apply to the project. Keep the order, so every blueprint the
user owns reads the same way.

## Contents
1. ARCHITECTURE.md (fullstack, living)
2. versions/vN.md (version snapshot / delta)
3. roles/<role>.md (role blueprint)

---

## 1. ARCHITECTURE.md

````markdown
# <Project name>: Architecture

> **Current version:** v1 · **Status:** Planning | Building | Shipped · **Last updated:** YYYY-MM-DD
> This document is the source of truth for what we are building. Read it fully before writing code.

## Agent instructions
- Build only what's in **Scope → Build** for the current version. Items under Defer or Cut are off-limits unless this file changes.
- Follow the **Folder structure** and **Conventions** exactly. New files go where the tree says.
- Use the **Data model** and **API** contracts exactly as written: same names, types and paths.
- If you need to deviate (a missing field, a better approach, a blocker), stop and propose a change to this file first. Don't silently diverge.
- Work milestone by milestone, in the **Build order**. A milestone is done only when its "Done when" line is true.

## Vision
<2–4 sentences in the user's own words: what this is, who it's for, why it matters.>

**Core job:** <one sentence: the thing a user comes to do>
**Users:** <primary persona(s)>
**v1 is done when:** <the demonstrable moment>

## Assumptions & constraints
- <constraint or assumption: deadline, team, budget, platforms, scale>

## Scope

| Feature | Verdict | Version | Why |
|---|---|---|---|
| Email + password sign-up | Build | v1 | Needed for any personal data |
| Social login | Defer | v2 | Nice to have; add if sign-up drop-off is high |
| AI recommendations | Cut | — | Needs usage data v1 won't have; revisit after 1k users |
| Team accounts | Prepare | v2 | `organization_id` nullable on core tables now; retrofitting is expensive |

## System overview
```mermaid
flowchart LR
  Client[Web app] --> API[App server]
  API --> DB[(Postgres)]
  API --> Storage[(Object storage)]
```
<A short paragraph: architecture shape (e.g. modular monolith) and how a request flows.>

## Tech stack
| Layer | Choice | Notes |
|---|---|---|
| Frontend | | |
| Backend | | |
| Database | | |
| Auth | | |
| Hosting | | |
| Other | | (payments, email, jobs, storage...) |

## Data model
```mermaid
erDiagram
  USER ||--o{ PROJECT : owns
```

### `users`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | PK, default gen_random_uuid() | |
| email | text | unique, not null | lowercased |
| created_at | timestamptz | not null, default now() | |

Indexes: <list> · Relationships: <list> · Delete behavior: <cascade/restrict/soft-delete>

<repeat for each table>

## API
Grouped by feature. Auth: <how requests are authenticated>. Errors: <shape>.

| Method | Path | Auth | Request | Response | Notes |
|---|---|---|---|---|---|
| POST | /api/auth/signup | public | `{email, password}` | `{user}` | |

## Folder structure
```
<actual tree, by feature, with a comment on each important folder>
```

## Conventions
- Naming: <files, components, DB columns, routes>
- Validation: <where and with what>
- Errors: <how they're raised and returned>
- Config/secrets: <env vars list and where they live>
- Testing: <what gets tested and how>

## Cross-cutting
<auth & permissions model, security notes, logging/monitoring, performance budgets — only what applies>

## Build order
### M1: Skeleton
- [ ] <task>
**Done when:** <verifiable statement>

### M2: <core loop>
...

## Inspiration
<only when reference apps were used; format in references/inspiration.md>

## Decisions
| # | Decision | Alternative considered | Why | Status |
|---|---|---|---|---|
| D1 | Modular monolith | Microservices | One dev, one deploy; split later along module seams | Active |

## Open questions
- <things the user must answer; each with your current default>

## Version history
- v1 (YYYY-MM-DD): initial blueprint
````

---

## 2. versions/vN.md

For **v1**, write a short record. Don't copy ARCHITECTURE.md (it already is the v1 plan):

````markdown
# v1: <theme>
> **Planned:** YYYY-MM-DD · Full plan: ARCHITECTURE.md (archived to versions/v1-full.md when v2 is planned)

**Build:** feature, feature, feature
**Defer:** feature (→ v2: trigger), ...
**Cut:** feature (reason), ...
**Prepare:** seam (for what)
**Key decisions:** D1 stack, D2 ..., D3 ...
**Milestones:** M1 Skeleton · M2 ... · M3 ...
````

For **v2+**, write a delta:

````markdown
# v<N>: <theme of this version>

> **Builds on:** v<N-1> · **Planned:** YYYY-MM-DD

## Why this version
<goals; what was learned from v<N-1>>

## Reality check on v<N-1>
| Planned | What actually shipped | Action |
|---|---|---|

## Scope
<Build / Defer / Cut / Prepare table for this version, including items carried over from earlier Defer lists.
Every Build row's Why starts with its origin: Ask / Needed by <ask> / Carry-over.>

### Suggested (not in scope)
- <architect's ideas: one line each, with what they'd add; the user can promote them>

## Files
- versions/v<N-1>-full.md: the previous ARCHITECTURE.md, preserved unchanged

## Changes
### Added
### Changed
### Removed

## Schema migrations (in order)
1. <step>: destructive? yes/no · data handling: <...>

## Breaking changes
| Contract | Before | After | Migration for clients |
|---|---|---|---|

## New / superseded decisions
## Build order
## Roles affected
- roles/frontend.md: derived from v<N-1>, needs a refresh (<what changes>)
````

---

## 3. roles/<role>.md

````markdown
# <Project>: <Role> blueprint

> **Derived from:** ARCHITECTURE.md v<N> (YYYY-MM-DD) · **Role:** <role>
> This document is self-contained for <role> work. The parent ARCHITECTURE.md wins on any conflict. Raise changes under "Parent change requests"; don't diverge.

## Agent instructions
<the same rules as the parent, scoped to this role>

## Context (from parent)
<2–3 lines of vision + core job, and this role's slice of the v<N> scope (only the rows that touch this role)>

## Contracts this role depends on / provides
<copied verbatim from the parent: endpoints, payloads, shared types, env vars, events>

## <Role-specific sections: see references/roles.md>

## Folder structure (<role>)
## Conventions (<role>)
## Decisions (<role>-level)
## Build order (aligned to parent milestones)
| Role milestone | Depends on parent milestone | Can mock? | Done when |
|---|---|---|---|

## Parent change requests
| Request | Why | Status |
|---|---|---|
````
