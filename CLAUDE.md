# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

This directory currently contains **only specifications**, not code. There is no `package.json`, no source tree, and the folder is not a git repo. The two files here are Turkish-language build specs intended to be handed to Claude Code so it scaffolds the actual project:

- `01-saas-mikro.md` — generic Next.js 16 + Clerk + Drizzle/Neon + Stripe micro-SaaS skeleton. Acts as the **base template** any sector-specific spec extends.
- `21-pet-shop-veteriner.md` — pet shop + veterinary clinic variant (owners/pets/vaccinations/appointments/products/orders, WhatsApp reminders, Cloudflare R2 for pet photos, n8n cron workflows).

When the user asks to "build the project," assume they mean: read both specs, treat `01-saas-mikro.md` as the foundation, then layer the domain schema/routes/workflows from `21-pet-shop-veteriner.md` on top.

## Target stack (defined by the specs, not yet installed)

Node 22+ / pnpm 9+, Next.js 16 App Router, TypeScript strict, Tailwind v4, `@clerk/nextjs` 6, `drizzle-orm` 0.36 + `@neondatabase/serverless`, Stripe 17, deploy to Vercel. The pet-shop variant also assumes Cloudflare R2 and WhatsApp/n8n for messaging.

Expected scripts once scaffolded: `pnpm dev`, `pnpm build`, `pnpm db:generate`, `pnpm db:migrate`.

## Architectural conventions the specs lock in

These come straight from `01-saas-mikro.md` and the agent is expected to follow them — do not invent alternatives:

- **Clerk user ID is the primary key on `profiles`.** Do not create a separate `users` table; Clerk is the source of truth for identity. Domain tables (e.g. `owners`) link via `clerk_id`.
- **Stripe webhook must read the raw body** with `await req.text()` — never `req.json()` — and verify with `stripe.webhooks.constructEvent`. Skipping this breaks signature verification.
- **Webhook idempotency** via an `events` table keyed on Stripe's `event.id` (column `externalId`). Duplicate events early-return before any side effect.
- **Plan derivation** goes through `lib/stripe.ts` → `PRICE_TO_PLAN` map → `planFromPriceId()`. When prices change, update the map, not the call sites.
- **`middleware.ts`** uses Clerk's `createRouteMatcher` to protect `/dashboard(.*)` and `/api/stripe/checkout`. The webhook route is intentionally unprotected.
- **Server vs client auth**: `auth()` / `currentUser()` are server-only; `useUser()` is client-only. Landing and dashboard pages are **server components** by default.
- **Drizzle schema lives in `lib/schema.ts`**, db client in `lib/db.ts` (Neon HTTP driver), Stripe in `lib/stripe.ts`, auth helpers in `lib/auth.ts`. `getOrCreateProfile()` is the canonical entry point for "give me the current user's profile row, creating it lazily."

## Domain-specific notes for the pet-shop variant

- **Vaccination scheduling is computed**, not hand-entered: `/api/asi/plan/[petId]` returns the standard schedule for `species + age`, and the cron at `/api/hatirlat/asi/route.ts` fires reminders at T-14 / T-7 / T-1 days based on `vaccinations.nextDueAt`.
- **Mama (food) subscriptions** reuse the same Stripe subscription plumbing as the SaaS base — one Stripe customer can have both a SaaS plan and product subscriptions; do not duplicate webhook handling.
- Turkish enum values are intentional (`"kedi" | "kopek" | ...`, `"rezerve" | "geldi" | ...`). Keep them as-is; the UI is Turkish.

## Build order (from `01-saas-mikro.md` §"Adım Adım Build Talimatı")

The spec lists 20 ordered steps from `package.json` → `tsconfig` → `drizzle.config.ts` → `lib/*` → `middleware.ts` → `app/*` → `.env.example`. Follow that order when scaffolding so dependencies resolve correctly (e.g. `lib/schema.ts` exists before `lib/db.ts` imports it).

## Acceptance criteria

Both specs end with a `Kabul Kriterleri` checklist. Treat those as the test plan — after scaffolding, walk through them (install, migrate, dev server, sign-up, dashboard redirect-when-signed-out, Stripe test card `4242 4242 4242 4242`, webhook via `stripe listen`, `/api/health` returns 200, plus the pet-shop flows for auto-vaccination schedule and reminder cron).
