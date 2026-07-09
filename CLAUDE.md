# Tusk — Agent Guide

Tusk is a mobile-first meal planning app: plan whole-food, goal-aligned meals in advance; track deviations only. Free, open community, vegan-first.

## Stack

Expo / React Native (+ Expo Web) · TypeScript strict · Supabase (Postgres, Auth, Storage) · TanStack Query · PostHog · Sentry. No custom API server; RLS is the authorization model.

## Documents (read selectively, not fully)

- `docs/VISION.md` — founder intake, source of truth for regeneration
- `docs/product-vision.md` — strategy, personas, MVP scope, **voice & tone rules**
- `docs/prd.md` — technical spec: data model, API, FRs, screens, edge cases
- `docs/product-roadmap.md` — **the build plan.** Work the first unchecked task; each phase lists exactly which PRD/vision sections to read.
- `docs/design.md` — design tokens (not yet generated; run Design System skill before styling)

## Workflow

1. Find the current phase in `docs/product-roadmap.md`; read only that phase's Reference sections.
2. Implement tasks in order. After each task: mark `- [x]` and update the status line (`**Status:** X/68`).
3. Every task's Notes end with a verification step — run it.
4. Phase complete → branch `phase-{N}/{slug}`, commit, push, PR. Review before next phase.

## Hard Rules

- **All nutrition amounts are grams internally.** Display units are presentation only.
- **All nutrition math lives in `src/lib/nutrition.ts`** — pure functions, unit-tested. Never inline macro arithmetic in components.
- **No guilt language in any user-facing string.** Voice: calm coach. See `docs/product-vision.md` § Voice & Tone Guide. "Thursday sits 180 kcal over — the week is still on track", never "You failed your target."
- **RLS on every user-data table before client code touches it.** Schema changes only via `supabase/migrations/` (Supabase CLI), never dashboard-only.
- **Body/goal data is sensitive:** never in analytics events, never in Sentry payloads.

## Commands

```bash
npx expo start          # dev server (web + simulators)
npm run typecheck       # tsc --noEmit
npm run lint
npm run test
supabase start          # local stack
supabase db push        # apply migrations
npm run types:gen       # regenerate src/types/supabase.ts
```

(Available after Phase 0 scaffolding — see roadmap TASK-001…012.)
