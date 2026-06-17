# CLAUDE.md — StemLedger

Operating context for Claude Code. Read this fully before each task. Keep it updated as the architecture evolves.

## What we're building

StemLedger is a multi-tenant SaaS for floral & decor studios. A studio subscribes, onboards (profile, pricing, inventory, flower catalog), and runs its business: events whose **recipes are the single source of truth**, deriving the client quote, the wholesale order, cross-event inventory commitments, and the client-facing proposal. The defining feature is that one recipe edit updates quote + order + inventory together.

## Product principles (do not violate)

- **One source of truth.** Recipes drive everything downstream. Never let quote, order, or inventory hold independent state that can drift from recipes.
- **The vendor's numbers, not ours.** Markup, labor rate, shrinkage, deposit %, catalog costs, and inventory counts are all per-studio config. No hardcoded pricing in business logic.
- **Calm surfaces.** The home screen stays minimal. Complexity lives in event detail and settings, never on the landing surface.
- **Tenant isolation is sacred.** A studio must never read or write another studio's data. Enforce at the database layer, not just the app.

## Tech stack (the agreed architecture)

- **Framework:** Next.js (App Router) + TypeScript, strict mode.
- **DB:** Postgres (Supabase or Neon). **Drizzle ORM** for typed schema + migrations.
- **Multi-tenancy:** shared schema with a `studio_id` column on every business table + Postgres Row-Level Security (RLS) policies. Every query runs in the authenticated studio's context.
- **Auth:** email/password + Google to start; design the auth layer so enterprise **SSO (SAML/OIDC) and SCIM** can be added later (WorkOS is the planned path — keep auth provider-agnostic behind our own `getSession()`/`getStudioContext()` helpers).
- **RBAC:** roles `owner | admin | member | viewer` via a `studio_members` table. Authorization checked in a single `authorize(action, resource)` layer, not scattered through handlers.
- **Billing:** Stripe (Checkout + Customer Portal + webhooks). Plans with seat counts and a trial. Subscription status gates the app.
- **UI:** Tailwind. Preserve the existing design system below — do NOT swap in a generic component-library look.
- **Validation:** Zod on every API boundary. No untyped input reaches the DB.
- **Testing:** Vitest (unit/integration), Playwright (e2e). Business math (the calc engine) must have thorough unit tests.
- **Observability:** structured logging, Sentry for errors, an `audit_log` table for security-relevant actions.
- **Deploy:** Vercel + managed Postgres. CI on GitHub Actions: typecheck, lint, test, migrate-check on every PR.

## Design system (carry over from the prototype — keep this identity)

World: "cold storage + cut stem." Restrained, editorial, not SaaS-generic.

- Palette: ink `#1B2420`, bloom `#BC5468`, stem `#5F8568`, sage `#8AA890`, paper `#F4F2EC`, card `#FFFFFF`, edge `#DCD6CB`, muted `#7B786F`.
- Type: a serif display (Georgia-class) for headings paired with a sans utility face for data/labels/UI chrome.
- Motion: subtle (~160ms), respect `prefers-reduced-motion`.
- A11y floor: visible keyboard focus, labelled controls, responsive to mobile.

## Domain model (source of truth for schema)

Tables (all business tables carry `studio_id`):

- `studios` — id, name, city, currency, stripe_customer_id, subscription_status, trial_ends_at, created_at
- `users` / `studio_members` — membership + role linking users to studios
- `pricing` — studio_id (1:1): markup, labor_rate, waste, deposit_pct
- `stems` — id, studio_id, name, supplier, per_bunch, bunch_cost, hex
- `goods` — id, studio_id, name, owned, rent_price
- `events` — id, studio_id, couple, date, venue, status, palette (jsonb)
- `recipes` — id, event_id, label, qty, labor_min
- `recipe_stems` — recipe_id, stem_id, count
- `recipe_goods` — recipe_id, good_id, count
- `audit_log` — id, studio_id, actor_user_id, action, target, metadata, created_at

## The calc engine (port verbatim, then test)

Given an event's recipes + the studio's stems/goods/pricing, compute: per-stem demand → wholesale order (round up to bunch minimums, apply waste buffer) → stem COGS → quote (stem COGS × markup + labor hours × rate + goods rental revenue) → margin → cross-event inventory peaks (events within 2 days share a window; flag when combined demand > owned). This logic already exists in the prototype as `computeEvent`; reuse it exactly and cover it with unit tests before building UI on top.

## Working agreements

- Plan before large changes; show the plan and wait for confirmation on anything touching auth, billing, RLS, or schema.
- Every schema change ships as a migration, never a manual edit.
- Never commit secrets. Use `.env.local`; document required vars in `.env.example`.
- After each feature: run typecheck + tests; update this file if architecture changed.
- Prefer small, reviewable PRs over large ones.
