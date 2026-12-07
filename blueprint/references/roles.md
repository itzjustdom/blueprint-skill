# Role blueprints: what each role needs

A role blueprint adds depth to the parent. Every role doc also gets the common sections from
the template (contracts, folder structure, conventions, decisions, build order, parent
change requests). Below are the role-specific sections to add.

## Frontend (web)
- **Routes & screens:** a table of route, screen name, purpose, auth required, and data it needs (→ endpoint).
- **Navigation map:** how screens connect, as a small Mermaid flowchart for the core loop.
- **Component architecture:** the layout shell, shared UI primitives, and feature components,
  shown as a tree for the main screens. Say which components are server or client components where relevant.
- **State management:** what's server state (cached fetches, e.g. TanStack Query or RSC), what's
  URL state (filters, tabs), what's local UI state, and what, if anything, needs a global store and why.
- **Data fetching:** each endpoint mapped to its hook or loader, cache keys, invalidation after mutations, and optimistic updates where they help.
- **Forms & validation:** the library, with schemas shared with the backend where possible.
- **States:** loading, empty, error and success for each screen. Agents skip these unless they're written down.
- **Styling & design system:** the approach (Tailwind, CSS modules, component library), tokens, and responsive breakpoints.
- **Accessibility:** baseline requirements (keyboard, focus, labels, contrast).
- **Auth on the client:** session handling, protected routes, redirect behavior.
- **Mocking:** how to build ahead of the backend (MSW, fixtures generated from the API contract).
- **Performance budget:** only if it matters for this product.

## Backend / API
- **Module breakdown:** each module with its responsibilities, the tables it owns, and the services it exposes.
- **Full endpoint spec:** each endpoint with validation rules, permission checks, side effects, and errors returned.
- **Data access:** the ORM, migration workflow, seed data, and transaction boundaries.
- **AuthN/AuthZ:** how identity is resolved per request, and the permission model (who can do what to which resource).
- **Background jobs & events:** each job's trigger, payload, retries and idempotency.
- **Integrations:** each third party with the wrapper interface, webhooks and secrets.
- **Observability:** logging fields, error tracking and health checks.
- **Testing:** unit vs integration split, and how test data and the test DB are set up.

## Mobile
- Screens and navigation stack (tabs, stacks, modals), offline/caching strategy, push
  notifications, deep links, permissions (camera, location), app store requirements, OTA updates,
  and how it shares the API contract with web.

## Data / analytics / ML
- Event tracking plan (event name, properties, when it fires), warehouse or pipeline,
  metrics definitions, and for ML: model inputs/outputs, where inference runs, evaluation, fallbacks.

## DevOps / platform
- Environments (local, preview, staging, prod), CI/CD pipeline steps, infrastructure list,
  secrets management, backups and restore drill, monitoring and alerts, cost estimate.

## Design (UI/UX)
- User flows for the core loop, screen inventory (matching frontend routes), design tokens,
  component inventory, content and copy needs, accessibility targets.

## Other roles
For any role not listed, ask: what decisions does this person make day to day, and what do
they need to know from the parent to make them without asking anyone? Write those sections.
