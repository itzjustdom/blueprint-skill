# Architecture decision defaults

These are starting points, not rules. Pick the default unless the project's constraints give
a concrete reason not to, and write that reason in the Decisions table. When the user names
a preference, use it unless it causes a real problem.

## Shape
- **Modular monolith by default.** One deployable, internally split by feature module with
  clear boundaries (each module owns its tables and exposes functions or services, not raw
  table access, to the other modules). This gives about 90% of the benefit of services at 10% of the cost,
  and the seams make a later split possible.
- Use separate services only for a real need: different scaling profiles (video
  transcoding), different languages (an ML model in Python next to a TS app), or separate teams.
- Use background jobs (a queue) for anything slower than about 1s or that touches third parties:
  email, webhooks, imports, AI calls.

## Stack defaults (adjust to the user's skills)
- **Web app, solo or small team, TypeScript:** Next.js (App Router) or React + Vite SPA
  with a separate API. Prefer the Next.js fullstack setup when SEO, marketing pages or a single
  deploy matter. Prefer a separate API when mobile clients or third parties will use it.
- **Python shop / data- or AI-heavy:** FastAPI + Postgres, with a separate frontend.
- **Mobile:** React Native (Expo) when the team knows React and needs both platforms.
  SwiftUI or Kotlin when the app is single-platform and needs a native feel.
- **Database: Postgres** unless there's a reason not to. It's relational, has JSONB for
  flexible bits, full-text search, and runs everywhere. SQLite works for local-first,
  single-user or embedded apps. Reach for document stores only for truly schemaless data.
- **ORM / queries:** Prisma or Drizzle (TS), SQLAlchemy (Python). Migrations are mandatory
  and versioned in the repo.
- **Auth:** use a provider or library (Clerk, Auth.js, Supabase Auth, Better Auth) rather than
  hand-rolling password storage, sessions and resets. Hand-roll only with a reason.
- **Payments:** Stripe. Store only Stripe IDs and the subscription status you mirror from
  webhooks. Never store card data.
- **Files:** S3-compatible object storage, with DB rows holding the key and metadata.
- **Hosting:** the simplest option that fits: Vercel/Netlify for frontend and Next.js,
  Railway/Render/Fly for API and workers, managed Postgres (Neon, Supabase, RDS).

## Data modeling
- Use UUID primary keys (or ULIDs/UUIDv7 for sort order) when IDs appear in URLs or are
  merged across systems. Serial integers are fine for internal-only tables.
- Use `created_at` / `updated_at` timestamptz on every table.
- Model money as integer minor units (cents) plus a currency code. Never use floats.
- Use enums for small fixed sets, and lookup tables when admins will edit the values.
- Soft delete (`deleted_at`) only where recovery or audit actually matters. It complicates
  every query.
- Index every foreign key and every column you filter or sort on in a hot path.
- **Multi-tenancy:** if teams or organizations are plausible within a year, add `organization_id`
  to tenant-owned tables in v1 (a "Prepare" item). Retrofitting tenancy is one of the most
  expensive migrations there is.
- Normalize by default, and denormalize deliberately (counters, cached aggregates) with a note on
  how the value stays in sync.

## API
- REST with feature-grouped routes is the default. Use server actions or RPC when the
  frontend is the only client and lives in the same repo. Use GraphQL only when many clients need
  very different shapes.
- Use one consistent error shape, e.g. `{ error: { code, message, details? } }`.
- Validate at the boundary with a schema library (Zod, Pydantic) and share types with
  the client where possible.
- Use cursor pagination for feeds or anything growing without bound; offset is fine for small admin lists.

## Scope triage heuristics
- **Usually Build in v1:** auth, the core loop end to end, basic settings, error and empty states, a
  way for the owner to see what's happening (even a raw admin page), deploy pipeline.
- **Usually Defer:** social login, notifications beyond essential email, roles and
  permissions beyond owner/member, analytics dashboards, i18n, offline mode, theming,
  integrations, mobile apps (when web works).
- **Usually Cut or challenge:** features that need data v1 won't have (recommendations,
  personalization), "AI" without a specific job to do, building your own versions of what SaaS
  provides (auth, email delivery, search at small scale), premature microservices or
  Kubernetes, real-time where polling works.
- **Usually Prepare:** tenancy columns, an abstraction around a third party you may
  swap, consistent IDs, a module boundary where a future service would split off.

## Scaling the blueprint over versions
- Design v1's schema for v1's features plus the likely v2 (via Prepare), and no further.
- Prefer additive migrations (new nullable column, then backfill, then add the constraint) to
  destructive ones.
- Version public APIs (`/v1/...`) only when external clients exist. Internal clients
  move in lockstep.
