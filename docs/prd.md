# PRD — Tusk

## 1. Overview

### Product Summary

**Tusk** — Tusk helps health-conscious cooks plan whole-food, goal-aligned meals in advance, so nutrition becomes intentional, not reactive. Users set a body-composition goal, build recipes from an ingredient-first database, assign them to a weekly plan with live macro feedback, generate a consolidated shopping list, and cook with step-by-step guidance. Off-plan eating is logged as deviations only — the plan is the reference frame.

### Objective

This PRD covers the MVP defined in `docs/product-vision.md` § Product Strategy: goal setup & macro targets, vegan-focused ingredient database, recipe builder with live nutrition and scaling, weekly planner with live macro aggregation, shopping list generation, cooking mode, deviation logging & week summary, accounts & sync, and a starter recipe pack. Everything in § Explicitly Out of Scope (recipe sharing, AI generation, barcode import, non-vegan modes, households, micronutrients) is excluded.

### Market Differentiation

Tracker-first incumbents are built on a branded-food database, a daily log, and a retrospective score. Tusk inverts the chassis: ingredient-first data, plan-first workflow, deviation-only logging. Technically this means three things must be excellent: (1) ingredient search that resolves whole-food vegan staples on first hit, (2) nutrition aggregation that recomputes live and correctly under portion scaling, and (3) a planner UI where assigning recipes to days gives instant target feedback. If those three are right, the differentiation is real; if any is sloppy, Tusk is just another app.

### Magic Moment

The user assigns recipes to the week and watches daily macro bars fill toward their goal — a week aligned to targets in one sitting, zero manual math. Implementation requirements: goal setup completes in < 2 minutes; starter recipes guarantee a non-empty recipe library on first session; macro aggregation is computed client-side from already-loaded plan data so bars update in < 100 ms with no server round-trip; portion changes and recipe swaps update bars without a save step (optimistic UI, background sync).

### Success Criteria

- Time from signup to a 3-day plan with visible macro bars: < 20 minutes (one session), with starter recipes only.
- Macro bar update latency on plan change: < 100 ms (client-side computation).
- Ingredient search first-hit rate on the curated vegan-staple list: > 90%.
- Recipe entry (8 ingredients + steps): < 3 minutes.
- Shopping list matches plan exactly, including after mid-week edits.
- All P0 functional requirements implemented; app runs on iOS, Android, and web from one Expo codebase; data syncs across devices via Supabase.

## 2. Technical Architecture

### Architecture Overview

```mermaid
graph TD
    subgraph Clients
        A[iOS app - Expo/RN]
        B[Android app - Expo/RN]
        C[Web app - Expo Web / react-native-web]
    end
    subgraph Supabase
        D[Supabase Auth]
        E[PostgREST API + RLS]
        F[(PostgreSQL)]
        G[Edge Functions - optional RPC]
    end
    H[PostHog - analytics]
    I[Sentry - error tracking]
    J[Resend - transactional email via Supabase SMTP]

    A & B & C -->|supabase-js| D
    A & B & C -->|supabase-js queries/mutations| E
    E --> F
    G --> F
    D -->|auth emails| J
    A & B & C --> H
    A & B & C --> I
```

No custom API server. Clients talk to Supabase directly through `supabase-js`; Row Level Security enforces per-user data access. Heavier server-side operations (shopping list consolidation) are Postgres functions called via RPC.

### Chosen Stack

| Layer | Choice | Rationale |
|---|---|---|
| Frontend | Expo / React Native (+ Expo Web) | One TypeScript codebase for iOS, Android, web; web build doubles as desktop experience; best AI-tool support; OTA updates |
| Backend | Supabase | PostgreSQL fits relational domain (ingredients↔recipes↔plans); open source & self-hostable, matching community vision; auth/storage/realtime included |
| Database | Supabase Database (PostgreSQL) | Relational integrity for nutrition data; RLS for per-user isolation |
| Auth | Supabase Auth | Email/password + OAuth; integrates with RLS; free |
| Payments | None | Free open community app |
| Analytics | PostHog | Free tier (1M events/mo); React Native SDK; open source |
| Email | Resend | Auth emails via Supabase custom SMTP; 3,000 emails/mo free |
| Error tracking | Sentry | `@sentry/react-native` with Expo support; free tier sufficient |

### Stack Integration Guide

**Setup order:**

1. `npx create-expo-app@latest tusk --template default` (TypeScript template) — then enable Expo Router.
2. Create Supabase project; save `SUPABASE_URL` and `SUPABASE_ANON_KEY`.
3. Install `@supabase/supabase-js` and configure the client with `AsyncStorage` (`@react-native-async-storage/async-storage`) as auth storage on native; default localStorage on web.
4. Define schema as SQL migrations in `supabase/migrations/` using the Supabase CLI (`supabase db push` / local dev with `supabase start`). Never edit schema through the dashboard only — migrations are the source of truth in the repo.
5. Enable RLS on every table before writing any client code that touches it.
6. Seed ingredients + starter recipes via `supabase/seed.sql`.
7. Add Sentry (`npx @sentry/wizard@latest -i reactNative`), then PostHog (`posthog-react-native`).
8. Configure Resend as Supabase custom SMTP (Supabase dashboard → Auth → SMTP) and customize auth email templates.

**Known integration patterns & gotchas:**

- Expo + supabase-js: on native, polyfill `URL` if needed (`react-native-url-polyfill/auto` import at app entry). Set `detectSessionInUrl: false` on native, `true` on web (OAuth redirects).
- Auth deep linking: OAuth on native needs `expo-auth-session`/`expo-web-browser` and a redirect scheme in `app.json` (`scheme: "tusk"`). Supabase redirect URLs must include both the web origin and `tusk://` scheme.
- State management: TanStack Query (`@tanstack/react-query`) for server state with optimistic updates on plan mutations; Zustand only if genuinely needed for local UI state. Macro aggregation is a pure function over cached plan+recipe data — keep it in `src/lib/nutrition.ts`, unit-tested hard.
- All nutrition amounts stored in grams internally (`amount_g`); display units are a presentation concern.
- Timestamps: `timestamptz` everywhere; plan dates are `date` (no time) in the user's local sense — store the calendar date the user picked, no timezone conversion.
- Expo Web: verify each native-module choice supports web (`expo-keep-awake` does; some don't). Gate native-only code with `Platform.OS`.

**Environment variables** (Expo requires the `EXPO_PUBLIC_` prefix for client-exposed values):

```
EXPO_PUBLIC_SUPABASE_URL=
EXPO_PUBLIC_SUPABASE_ANON_KEY=
EXPO_PUBLIC_POSTHOG_API_KEY=
EXPO_PUBLIC_POSTHOG_HOST=https://eu.i.posthog.com
SENTRY_DSN=            # via sentry config plugin
SENTRY_AUTH_TOKEN=     # CI only, source-map upload
```

Resend API key lives only in Supabase SMTP config, never in the client.

### Repository Structure

```
tusk/
├── app/                        # Expo Router routes
│   ├── (auth)/                 # sign-in, sign-up, forgot-password
│   ├── (onboarding)/           # goal setup wizard
│   ├── (tabs)/
│   │   ├── index.tsx           # Week planner (home)
│   │   ├── recipes/            # library, [id] detail, edit
│   │   ├── shopping.tsx        # shopping list
│   │   └── summary.tsx         # week summary + deviations
│   ├── cooking/[recipeId].tsx  # cooking mode (modal stack)
│   └── settings.tsx
├── src/
│   ├── components/
│   │   ├── ui/                 # primitives per docs/design.md
│   │   └── features/           # MacroBar, PlannerGrid, IngredientSearch, ...
│   ├── lib/
│   │   ├── supabase.ts         # client init
│   │   ├── nutrition.ts        # pure macro math: targets, aggregation, scaling
│   │   ├── shoppingList.ts     # client-side helpers
│   │   └── analytics.ts        # PostHog event helpers
│   ├── hooks/                  # useWeekPlan, useRecipes, useTargets, ...
│   └── types/                  # generated supabase types + domain types
├── supabase/
│   ├── migrations/             # SQL migrations (source of truth)
│   ├── seed.sql                # ingredients + starter recipes
│   └── functions/              # edge functions (none for MVP)
├── data/
│   └── ingredients/            # curation pipeline: raw sources → seed CSV
├── docs/                       # VISION, product-vision, prd, roadmap, design
├── .github/workflows/          # CI: typecheck, lint, test, EAS build
├── app.json / app.config.ts
└── package.json
```

### Infrastructure & Deployment

- **Supabase Cloud** free tier for MVP (self-hosting stays possible — it's the community promise, not the MVP path).
- **Mobile builds:** EAS Build + EAS Submit (free tier queue acceptable at MVP). OTA updates via EAS Update for JS-only changes.
- **Web:** `npx expo export --platform web`, deploy static output to Vercel or Netlify (free tier).
- **CI (GitHub Actions):** on PR — typecheck (`tsc --noEmit`), ESLint, unit tests (Vitest or Jest, especially `nutrition.ts` and `shoppingList` logic). On main — EAS Update publish; store builds triggered manually.
- **Database migrations:** applied via Supabase CLI in CI or manually; never dashboard-drift.

### Security Considerations

- RLS on every user-data table: `user_id = auth.uid()` policies for select/insert/update/delete. `ingredients` and starter recipes are world-readable; user-created ingredients/recipes readable only by owner (MVP — sharing later relaxes this deliberately).
- Only the anon key ships in the client; the service-role key never leaves server contexts (seeding, CI).
- Input validation with `zod` at every form boundary (amounts > 0, servings ≥ 1, sane kcal ranges) — Postgres `CHECK` constraints as the backstop.
- Supabase Auth defaults: JWT expiry 1 hour with refresh-token rotation; email confirmation enabled; Supabase built-in rate limiting on auth endpoints.
- Sentry: enable `sendDefaultPii: false`, scrub auth tokens/emails from breadcrumbs and events (beforeSend hook); never log request bodies containing user body data (weight, goals — this is sensitive personal data).
- GDPR posture (founder is EU-based): PostHog EU host; account deletion must cascade-delete all user data (FR covers it); privacy policy required before store submission.

### Cost Estimate

| Service | Free tier | Expected MVP usage | Cost (first 6 months) |
|---|---|---|---|
| Supabase | 500 MB DB, 50k MAU auth, 5 GB egress | ≤ a few hundred users | $0 |
| EAS (Expo) | Free build queue, limited monthly builds | A few builds/month | $0 (occasional wait) |
| Vercel/Netlify (web) | Generous static hosting | Static export | $0 |
| PostHog | 1M events/mo | Well under | $0 |
| Resend | 3,000 emails/mo | Auth emails only | $0 |
| Sentry | 5k errors/mo | Well under | $0 |
| Apple Developer | — | Required for App Store | $99/year |
| Google Play | — | One-time | $25 |

Total: ~$99/year Apple + $25 one-time Google; everything else $0 at MVP scale.

## 3. Data Model

All amounts in grams; all macros stored per 100 g on ingredients and computed everywhere else. Generated TypeScript types via `supabase gen types typescript`.

### Entity Definitions

```sql
-- Extends Supabase auth.users; one row per user, created by trigger on signup
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  display_name TEXT NOT NULL DEFAULT '',
  sex TEXT CHECK (sex IN ('male','female')),            -- for BMR formula only
  birth_year INT CHECK (birth_year BETWEEN 1900 AND 2100),
  height_cm NUMERIC(5,1) CHECK (height_cm BETWEEN 100 AND 250),
  weight_kg NUMERIC(5,1) CHECK (weight_kg BETWEEN 30 AND 300),
  activity_level TEXT CHECK (activity_level IN ('sedentary','light','moderate','active','very_active')),
  goal_type TEXT CHECK (goal_type IN ('build_muscle','lose_fat','maintain')),
  -- computed by app at onboarding, user-overridable:
  target_kcal INT CHECK (target_kcal BETWEEN 800 AND 8000),
  target_protein_g INT,
  target_carbs_g INT,
  target_fat_g INT,
  targets_customized BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ingredients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,                    -- English canonical name
  name_de TEXT,                          -- German name (founder market)
  category TEXT NOT NULL DEFAULT 'other' -- produce, legumes, grains, nuts_seeds,
    CHECK (category IN ('produce','legumes','grains','nuts_seeds','soy_products',
                        'oils_fats','spices_condiments','beverages','packaged','other')),
  kcal_per_100g NUMERIC(7,2) NOT NULL CHECK (kcal_per_100g >= 0),
  protein_per_100g NUMERIC(6,2) NOT NULL CHECK (protein_per_100g >= 0),
  carbs_per_100g NUMERIC(6,2) NOT NULL CHECK (carbs_per_100g >= 0),
  fat_per_100g NUMERIC(6,2) NOT NULL CHECK (fat_per_100g >= 0),
  fiber_per_100g NUMERIC(6,2),
  default_unit TEXT NOT NULL DEFAULT 'g',   -- g, ml, piece, tbsp, tsp, cup
  grams_per_unit NUMERIC(7,2),              -- e.g. piece of tofu block = 200
  is_vegan BOOLEAN NOT NULL DEFAULT true,
  source TEXT NOT NULL DEFAULT 'curated',   -- curated | usda | off | user
  source_ref TEXT,                          -- FDC id / OFF barcode
  created_by UUID REFERENCES auth.users(id) ON DELETE SET NULL, -- NULL = global
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE recipes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,  -- NULL = starter pack
  title TEXT NOT NULL CHECK (char_length(title) BETWEEN 1 AND 200),
  description TEXT NOT NULL DEFAULT '',
  servings NUMERIC(4,1) NOT NULL DEFAULT 2 CHECK (servings > 0),
  prep_minutes INT CHECK (prep_minutes >= 0),
  cook_minutes INT CHECK (cook_minutes >= 0),
  steps TEXT[] NOT NULL DEFAULT '{}',       -- ordered cooking steps
  image_path TEXT,                          -- Supabase Storage path, optional
  is_starter BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (is_starter = (owner_id IS NULL))
);

CREATE TABLE recipe_ingredients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  recipe_id UUID NOT NULL REFERENCES recipes(id) ON DELETE CASCADE,
  ingredient_id UUID NOT NULL REFERENCES ingredients(id) ON DELETE RESTRICT,
  amount_g NUMERIC(8,2) NOT NULL CHECK (amount_g > 0),  -- always grams internally
  display_amount NUMERIC(8,2),              -- what the user typed, e.g. 2
  display_unit TEXT,                        -- e.g. 'tbsp'; NULL = grams
  sort_order INT NOT NULL DEFAULT 0
);

CREATE TABLE plan_entries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  plan_date DATE NOT NULL,
  meal_slot TEXT NOT NULL CHECK (meal_slot IN ('breakfast','lunch','dinner','snack')),
  recipe_id UUID NOT NULL REFERENCES recipes(id) ON DELETE CASCADE,
  portions NUMERIC(4,2) NOT NULL DEFAULT 1 CHECK (portions > 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE shopping_lists (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  start_date DATE NOT NULL,
  end_date DATE NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (end_date >= start_date)
);

CREATE TABLE shopping_list_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  list_id UUID NOT NULL REFERENCES shopping_lists(id) ON DELETE CASCADE,
  ingredient_id UUID REFERENCES ingredients(id) ON DELETE SET NULL,
  name TEXT NOT NULL,                       -- denormalized; also holds manual items
  category TEXT NOT NULL DEFAULT 'other',
  total_amount_g NUMERIC(10,2),             -- NULL for manual free-text items
  display_text TEXT,                        -- "450 g red lentils" pre-rendered
  is_checked BOOLEAN NOT NULL DEFAULT false,
  is_manual BOOLEAN NOT NULL DEFAULT false
);

CREATE TABLE deviations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  eaten_on DATE NOT NULL,
  description TEXT NOT NULL,
  -- either linked to an ingredient/recipe with amount, or free-form estimate:
  ingredient_id UUID REFERENCES ingredients(id) ON DELETE SET NULL,
  recipe_id UUID REFERENCES recipes(id) ON DELETE SET NULL,
  amount_g NUMERIC(8,2) CHECK (amount_g IS NULL OR amount_g > 0),
  portions NUMERIC(4,2) CHECK (portions IS NULL OR portions > 0),
  kcal NUMERIC(7,1) NOT NULL CHECK (kcal >= 0),   -- resolved values, always stored
  protein_g NUMERIC(6,1) NOT NULL DEFAULT 0,
  carbs_g NUMERIC(6,1) NOT NULL DEFAULT 0,
  fat_g NUMERIC(6,1) NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

A `handle_new_user()` trigger on `auth.users` inserts the `profiles` row. An `updated_at` trigger maintains timestamps on `profiles` and `recipes`.

### Relationships

- `profiles` 1:1 `auth.users` (cascade delete — account deletion wipes everything downstream).
- `recipes` 1:many `recipe_ingredients` (cascade); `ingredients` 1:many `recipe_ingredients` (RESTRICT — a global ingredient in use cannot be deleted).
- `recipes` many:many `plan_entries` days (a recipe can appear in many slots; a slot references exactly one recipe; multiple entries per slot allowed — e.g. two snack items).
- `shopping_lists` 1:many `shopping_list_items` (cascade). Lists are snapshots at generation time plus manual edits; regeneration for the same date range replaces unchecked auto items and preserves checked + manual items.
- `deviations` optionally reference an ingredient or recipe; resolved macro values are always denormalized onto the row so history survives recipe edits.

### Indexes

```sql
CREATE INDEX idx_ingredients_name_trgm ON ingredients USING gin (name gin_trgm_ops);
CREATE INDEX idx_ingredients_name_de_trgm ON ingredients USING gin (name_de gin_trgm_ops);
-- requires CREATE EXTENSION pg_trgm; powers fuzzy ingredient search

CREATE INDEX idx_recipes_owner ON recipes(owner_id);
CREATE INDEX idx_recipe_ingredients_recipe ON recipe_ingredients(recipe_id);
CREATE INDEX idx_plan_entries_user_date ON plan_entries(user_id, plan_date);
-- week planner loads one user's date range constantly — hottest query in the app
CREATE INDEX idx_deviations_user_date ON deviations(user_id, eaten_on);
CREATE INDEX idx_shopping_list_items_list ON shopping_list_items(list_id);
```

## 4. API Specification

### API Design Philosophy

No custom REST layer. Clients use `supabase-js` (PostgREST) for CRUD with RLS enforcing ownership, plus two Postgres RPC functions for search and shopping-list generation. Errors surface as PostgREST error objects; wrap all calls in a thin typed data layer (`src/hooks/`) using TanStack Query. Pagination: recipes and ingredients use `.range()` with 30-item pages; plan queries are date-bounded, never paginated.

### Endpoints (data-access operations)

```typescript
// ---- Profile & targets ----
// read own profile
supabase.from('profiles').select('*').single()
// update body data / targets (onboarding + settings)
supabase.from('profiles').update({ weight_kg, goal_type, target_kcal, ... }).eq('id', userId)

// ---- Ingredient search (RPC, fuzzy, bilingual) ----
// CREATE FUNCTION search_ingredients(query text, max_results int DEFAULT 20)
// RETURNS SETOF ingredients — trigram similarity over name + name_de,
// exact-prefix matches ranked first, global rows before user rows.
supabase.rpc('search_ingredients', { query: 'tofu', max_results: 20 })

// create user-custom ingredient
supabase.from('ingredients').insert({ name, kcal_per_100g, ..., source: 'user', created_by: userId })

// ---- Recipes ----
// list own + starter recipes (RLS allows owner_id = auth.uid() OR is_starter)
supabase.from('recipes')
  .select('*, recipe_ingredients(*, ingredients(*))')
  .order('updated_at', { ascending: false }).range(0, 29)
// create/update: insert recipe, then diff-replace recipe_ingredients rows
supabase.from('recipes').insert({ title, servings, steps, ... }).select().single()
supabase.from('recipe_ingredients').insert(rows)  // batch
supabase.from('recipes').delete().eq('id', recipeId)  // cascades

// ---- Week plan ----
supabase.from('plan_entries')
  .select('*, recipes(*, recipe_ingredients(*, ingredients(*)))')
  .gte('plan_date', weekStart).lte('plan_date', weekEnd)
supabase.from('plan_entries').insert({ plan_date, meal_slot, recipe_id, portions })
supabase.from('plan_entries').update({ portions }).eq('id', entryId)
supabase.from('plan_entries').delete().eq('id', entryId)
// Macro aggregation happens CLIENT-SIDE in src/lib/nutrition.ts over this
// already-loaded data — no server call on every planner interaction.

// ---- Shopping list (RPC does consolidation server-side) ----
// CREATE FUNCTION generate_shopping_list(p_start date, p_end date)
// RETURNS uuid — sums amount_g * (portions / servings) per ingredient across
// the user's plan_entries in range, groups by ingredient, writes
// shopping_lists + shopping_list_items, preserves checked/manual items on
// regeneration, returns list id. SECURITY INVOKER (RLS applies).
supabase.rpc('generate_shopping_list', { p_start: weekStart, p_end: weekEnd })
supabase.from('shopping_list_items').update({ is_checked }).eq('id', itemId)
supabase.from('shopping_list_items').insert({ list_id, name, is_manual: true })

// ---- Deviations ----
supabase.from('deviations').insert({ eaten_on, description, kcal, protein_g, carbs_g, fat_g, ... })
supabase.from('deviations').select('*').gte('eaten_on', weekStart).lte('eaten_on', weekEnd)
supabase.from('deviations').delete().eq('id', deviationId)

// ---- Account ----
supabase.auth.signUp / signInWithPassword / signInWithOAuth / resetPasswordForEmail / signOut
// account deletion: RPC delete_own_account() → deletes auth user, cascades wipe all data
supabase.rpc('delete_own_account')
```

## 5. User Stories

### Epic: Goals & Targets

**US-001: Set my goal and get targets**
As Jonas, I want to enter my body data and goal so that Tusk computes daily calorie and macro targets I can trust.

Acceptance Criteria:
- [ ] Given a new account, when I complete the onboarding wizard (sex, birth year, height, weight, activity, goal), then I see target kcal/protein/carbs/fat with a one-line plain-language explanation of how they were derived.
- [ ] Given computed targets, when I edit any target value manually, then my values are saved, `targets_customized` is set, and recomputation never silently overwrites them.
- [ ] Edge case: implausible input (height 30 cm) → inline validation error, no save.

**US-002: Adjust my goal later**
As Jonas, I want to update my weight or goal in settings so that my targets stay current as my body changes.

Acceptance Criteria:
- [ ] Given updated body data, when I save, then recomputed targets are shown for confirmation before applying (unless customized — then I'm asked whether to keep custom values).

### Epic: Ingredients & Recipes

**US-003: Find ingredients instantly**
As Jonas, I want ingredient search to resolve whole-food vegan staples on the first try so that building recipes doesn't feel like fighting a database.

Acceptance Criteria:
- [ ] Given the seeded database, when I type "tofu", "linsen", or "nutritional yeast", then relevant results appear in < 300 ms, ranked sensibly.
- [ ] Given no match, when results are empty, then I'm offered "Create ingredient" with a pre-filled name.
- [ ] Edge case: 2-character queries → search waits for 3+ characters (debounced).

**US-004: Build a recipe with live nutrition**
As Jonas, I want to compose a recipe from ingredients and see per-serving nutrition update live so that I never do macro math.

Acceptance Criteria:
- [ ] Given the recipe builder, when I add ingredients with amounts, then per-serving kcal/protein/carbs/fat update after each addition without saving.
- [ ] Given a unit like tbsp or piece, when the ingredient has `grams_per_unit`, then conversion to grams is automatic and shown.
- [ ] Given a saved recipe, when I change servings from 2 to 5, then all ingredient quantities and per-serving nutrition stay correct.
- [ ] Edge case: deleting an ingredient row mid-edit → totals update instantly.

**US-005: Create a custom ingredient**
As Jonas, I want to add an ingredient Tusk doesn't know so that a missing item never blocks a recipe.

Acceptance Criteria:
- [ ] Given the create form, when I enter name + per-100g macros, then the ingredient saves, is immediately usable, and is visible only to me.

### Epic: Weekly Planning (Magic Moment)

**US-006: Plan my week against my targets**
As Jonas, I want to assign recipes to days and meals and watch daily macro bars fill toward my targets so that a goal-aligned week takes one sitting.

Acceptance Criteria:
- [ ] Given the week view, when I add a recipe (with portion count) to a day/meal slot, then that day's macro bars update in < 100 ms.
- [ ] Given a planned day, when I change a portion count or remove an entry, then bars update instantly, no save button.
- [ ] Given daily targets, when a day is within ±5% of kcal target, then the day reads as "on target" visually; shortfalls/overshoots are shown calmly with the delta (per `docs/design.md` states).
- [ ] Given a partially planned week, when I view the week header, then I see week-level totals vs. targets for planned days only.
- [ ] Edge case: same recipe planned twice in one day → both count.
- [ ] Edge case: recipe edited after planning → planned days reflect new nutrition (entries reference the recipe live).

**US-007: Start from starter recipes**
As a brand-new user, I want quality vegan recipes available immediately so that I can plan a week before entering any recipes of my own.

Acceptance Criteria:
- [ ] Given a fresh account, when I open the recipe library, then 15–25 starter recipes are browsable and plannable.
- [ ] Given a starter recipe, when I want to tweak it, then "Duplicate to my recipes" creates an editable copy.

### Epic: Shopping

**US-008: One-tap shopping list**
As Jonas, I want the week's plan collapsed into one consolidated shopping list so that I shop once and forget nothing.

Acceptance Criteria:
- [ ] Given a planned week, when I generate the list, then identical ingredients across recipes are summed (scaled by portions/servings), grouped by category, and rendered in sensible display units.
- [ ] Given the list in the store, when I tap an item, then it checks off with strikethrough; checked state persists and syncs.
- [ ] Given a mid-week plan change, when I regenerate, then unchecked auto items update, checked and manual items are preserved.
- [ ] Edge case: empty plan → generation disabled with calm empty-state copy.

### Epic: Cooking

**US-009: Cook from the plan**
As Jonas, I want step-by-step cooking mode with scaled quantities so that I cook without touching another app.

Acceptance Criteria:
- [ ] Given a planned meal, when I open cooking mode, then I see one step at a time in large type, with ingredient quantities scaled to my planned portions, and the screen stays awake.
- [ ] Given step navigation, when I swipe/tap next or back, then I move through steps; an ingredients overview is reachable at any time.

### Epic: Deviations & Week Summary

**US-010: Log off-plan eating in seconds**
As Jonas, I want to log a deviation in under 15 seconds so that reality is captured without a logging treadmill.

Acceptance Criteria:
- [ ] Given quick-add, when I search an ingredient/recipe and set an amount, then macros resolve automatically and save to the chosen day.
- [ ] Given something unlisted (restaurant meal), when I enter a description + estimated kcal (macros optional), then it saves as a free-form deviation.
- [ ] Given a saved deviation, when I view the day, then the impact reads plan-relative and calm: "Thursday now sits 180 kcal over — the week is still on track."

**US-011: Understand my week honestly**
As Jonas, I want a week summary of plan + deviations vs. targets so that I know where I stand without logging planned meals.

Acceptance Criteria:
- [ ] Given a week with plan and deviations, when I open the summary, then I see per-day and week totals: planned, deviations, combined vs. targets.
- [ ] Given calm-coach voice rules, when totals miss targets, then copy offers deltas and suggestions, never judgment language.

### Epic: Accounts & Sync

**US-012: Sign up and sync everywhere**
As Jonas, I want my data on my phone and the web so that I plan on the couch and cook from the counter.

Acceptance Criteria:
- [ ] Given email/password or OAuth signup, when I confirm my email, then I land in onboarding; sessions persist across app restarts.
- [ ] Given data created on one device, when I open another logged-in device, then plans, recipes, and lists are present (fresh on load; realtime not required for MVP).
- [ ] Given settings, when I delete my account, then all my data is permanently removed after an explicit confirmation.

## 6. Functional Requirements

**FR-001: Target computation** — Priority: P0
Description: Compute BMR via Mifflin-St Jeor (sex, weight, height, age from birth year), multiply by activity factor (1.2/1.375/1.55/1.725/1.9), adjust by goal (build_muscle +10%, lose_fat −20%, maintain ±0). Protein: build 1.8 g/kg, lose 2.0 g/kg, maintain 1.6 g/kg. Fat: 30% of kcal. Carbs: remainder. Round targets to friendly values (kcal to 50, macros to 5 g). Pure function in `src/lib/nutrition.ts` with unit tests against known-good examples.
Acceptance Criteria: matches hand-computed reference cases ±1 rounding step; explanation string generated alongside numbers.
Related Stories: US-001, US-002

**FR-002: Onboarding wizard** — Priority: P0
Description: Multi-step flow (welcome → body data → activity → goal → targets review) after first sign-in; skippable only after targets exist. Manual target editing sets `targets_customized`.
Acceptance Criteria: completable in < 2 minutes; validation per data-model CHECK ranges; targets persisted to `profiles`.
Related Stories: US-001

**FR-003: Ingredient database & search** — Priority: P0
Description: Seed ~500 curated vegan staples (hand-verified against USDA FDC / Open Food Facts) with bilingual names (EN/DE) and category tags. `search_ingredients` RPC with pg_trgm fuzzy matching, prefix-boost ranking, global-before-user ordering. Client debounce 250 ms, min 3 chars.
Acceptance Criteria: >90% first-hit rate on the curation list; <300 ms perceived latency; empty-result state offers ingredient creation.
Related Stories: US-003

**FR-004: Custom ingredients** — Priority: P0
Description: User-created ingredients (name, per-100g macros, optional unit conversion), private to creator via RLS, `source='user'`.
Acceptance Criteria: creatable inline from recipe builder without losing edit context.
Related Stories: US-005

**FR-005: Recipe builder** — Priority: P0
Description: Create/edit recipes: title, description, servings, prep/cook time, ordered ingredient rows (search + amount + unit), ordered steps, optional image (Supabase Storage). Per-serving nutrition recomputes on every edit, client-side. Unit entries convert to grams via `grams_per_unit`; unsupported units fall back to gram entry.
Acceptance Criteria: 8-ingredient recipe enterable in < 3 min; nutrition correct under serving-count changes; draft not lost on accidental back-navigation (confirm dialog).
Related Stories: US-004

**FR-006: Starter recipe pack** — Priority: P0
Description: 15–25 curated vegan recipes seeded with `owner_id NULL, is_starter true`, covering breakfast/lunch/dinner/snack, each with complete ingredients, steps, and verified nutrition. "Duplicate to my recipes" copies recipe + ingredient rows to the user.
Acceptance Criteria: fresh account can plan a full week from starters alone.
Related Stories: US-007

**FR-007: Weekly planner with live macro aggregation** — Priority: P0
Description: Week view (Mon–Sun, swipe between weeks) with four meal slots per day. Add recipe via slot tap → recipe picker (search + recent + starters) → portion count. Client-side aggregation in `nutrition.ts`: per-day kcal + macro totals vs. targets rendered as bars; week header shows planned-days totals. Optimistic mutations via TanStack Query with rollback on failure.
Acceptance Criteria: bar update < 100 ms after any plan change; aggregation unit-tested including multi-entry slots and fractional portions; works identically on mobile and web layouts.
Related Stories: US-006

**FR-008: Shopping list generation** — Priority: P0
Description: `generate_shopping_list(p_start, p_end)` RPC consolidates the date range's plan into grouped, summed items (see § 4). List screen: grouped by category, check-off with persistence, manual free-text items, regenerate button with checked/manual preservation semantics.
Acceptance Criteria: totals match plan exactly (property-tested against aggregation fixtures); regeneration preserves checked + manual items; check-off syncs across devices on reload.
Related Stories: US-008

**FR-009: Cooking mode** — Priority: P1
Description: Full-screen step-by-step view launched from a planned meal or recipe detail: one step per screen, large type, progress indicator, ingredient overview sheet, quantities scaled to planned portions, `expo-keep-awake` active.
Acceptance Criteria: navigable with thumb only; screen never sleeps while active; scaled quantities match planner math.
Related Stories: US-009

**FR-010: Deviation logging** — Priority: P1
Description: Quick-add from day view or summary: search ingredient/recipe with amount → macros resolve; or free-form description + kcal estimate (macros optional, default 0). Resolved values denormalized to the row. Delete allowed; no edit for MVP (delete + re-add).
Acceptance Criteria: linked path ≤ 15 s; free-form path ≤ 10 s; day and week totals update immediately.
Related Stories: US-010

**FR-011: Week summary** — Priority: P1
Description: Summary screen per week: per-day rows (planned, deviations, combined vs. target) + week totals; calm-coach copy generator for deltas (shared string templates, no ad-hoc judgment language).
Acceptance Criteria: numbers reconcile exactly with planner + deviations data; all copy passes the voice table in `docs/product-vision.md` § Voice & Tone.
Related Stories: US-011

**FR-012: Auth & account lifecycle** — Priority: P0
Description: Supabase Auth: email/password with confirmation, Google + Apple OAuth (Apple required for App Store if any social login ships), password reset, session persistence (AsyncStorage native / localStorage web), sign-out, `delete_own_account` RPC with double confirmation.
Acceptance Criteria: all flows work on iOS, Android, web; deletion removes every user row (verified by test).
Related Stories: US-012

**FR-013: Analytics events** — Priority: P1
Description: PostHog events for funnel metrics from product-vision § Success Metrics: `signup_completed`, `onboarding_completed`, `recipe_created`, `recipe_entry_abandoned`, `plan_entry_added`, `week_plan_completed` (≥4 days planned), `shopping_list_generated`, `cooking_mode_opened`, `deviation_logged`. No body-data properties on any event.
Acceptance Criteria: weekly-loop metric computable from events alone.
Related Stories: — (instrumentation)

**FR-014: Error tracking** — Priority: P1
Description: Sentry initialized at app entry, source maps uploaded in CI, PII scrubbing per § Security.
Acceptance Criteria: a thrown test error appears in Sentry with readable stack; no user email/body data in event payloads.

## 7. Non-Functional Requirements

### Performance
- Planner interaction → macro bar update: < 100 ms (client-side compute; no network on the critical path).
- Ingredient search: < 300 ms perceived (debounce + RPC round-trip).
- Cold start to interactive week view: < 3 s on a mid-range Android device; web LCP < 2.5 s.
- Week plan query payload (7 days, nested recipes): < 200 KB; use `select` column narrowing.

### Security
- RLS enabled on 100% of user-data tables; verified by automated policy tests (attempt cross-user reads in CI against a local Supabase).
- Auth: JWT 1 h expiry + refresh rotation; email confirmation on; Supabase rate limits on auth endpoints.
- Input validation: zod schemas on all forms; Postgres CHECK constraints as backstop; no raw string interpolation into queries (supabase-js parameterizes).
- Body/goal data treated as sensitive: never in analytics, never in error payloads, EU-hosted PostHog.

### Accessibility
- WCAG 2.1 AA: all interactive elements labeled (`accessibilityLabel`), macro bars carry text equivalents (never color-only meaning), dynamic type respected up to 130%, contrast per `docs/design.md` tokens, web fully keyboard-navigable.

### Scalability
- Supabase free tier comfortably serves the 90-day goal (≤ 50 weekly actives); schema requires no changes to reach thousands of users — the first real bottleneck is DB size from ingredient/recipe growth (500 MB), monitored monthly.

### Reliability
- Graceful offline behavior: cached week plan and shopping list remain viewable offline (TanStack Query persistence); mutations queue-or-fail with clear retry UI — full offline-first sync is explicitly out of MVP scope.
- Analytics/error services failing must never block app function (fire-and-forget wrappers).
- Target 99.5% effective uptime (bounded by Supabase free-tier SLA; acceptable at this stage).

## 8. UI/UX Requirements

> Visual tokens not yet defined. Run the Design System skill to create `docs/design.md` before implementation begins. Component names below are placeholders to be reconciled with that file.

### Screen: Week Planner (Home)
Route: `/(tabs)/` (index)
Purpose: The magic-moment screen — see, build, and adjust the week against targets.
Layout: Week header (date range, week-level target summary, week switcher) → vertical list of day cards; each day card shows date, per-day macro bars (kcal/protein/carbs/fat vs. targets), and four meal-slot rows with planned recipe chips (title, portions). FAB or slot-tap to add. On web ≥ 1024 px: 7-column grid, days side by side.

States:
- **Empty:** friendly prompt — "Nothing planned yet this week. Add a recipe to Monday to get started — or grab one from the starter pack." CTA opens recipe picker.
- **Loading:** skeleton day cards; never spinner-only.
- **Populated:** bars filled proportionally; on-target days visually settled, gaps shown with delta text ("−32 g protein").
- **Error:** inline retry card; cached data still shown if available.

Key Interactions:
- Tap empty slot → recipe picker sheet (search, recents, starters) → portion stepper → entry appears optimistically, bars animate.
- Tap planned chip → action sheet: change portions / view recipe / open cooking mode / remove.
- Swipe or arrows to change week; "today" always one tap away.

Components Used: `day-card`, `macro-bar`, `recipe-chip`, `sheet-recipe-picker`, `stepper-portions`, `week-header`.

### Screen: Recipe Library
Route: `/(tabs)/recipes`
Purpose: Browse own + starter recipes; entry point to builder.
Layout: Search bar, filter chips (My recipes / Starters / All, meal-type), card grid (image, title, per-serving kcal + protein), FAB "New recipe".

States: Empty (own) → starters shown with banner "Your recipes will live here — start with one of ours"; Loading → skeleton cards; Error → retry.

Key Interactions: tap card → Recipe Detail; long-press starter → Duplicate to my recipes; search filters list live.

Components Used: `card-recipe`, `search-input`, `chip-filter`, `fab`.

### Screen: Recipe Detail
Route: `/(tabs)/recipes/[id]`
Purpose: Review a recipe's ingredients, steps, nutrition; launch cooking mode; plan it.
Layout: Hero (image/title/times/servings), per-serving nutrition row, servings stepper (live-rescales displayed ingredient amounts), ingredient list, steps list. Primary actions: "Add to plan", "Cook now"; Edit for owned recipes; Duplicate for starters.

States: Loading skeleton; Error/not-found → back to library with toast.

Key Interactions: servings stepper rescales in place; "Add to plan" → day/slot/portions sheet.

Components Used: `nutrition-row`, `stepper-servings`, `list-ingredients`, `button-primary`.

### Screen: Recipe Builder
Route: `/(tabs)/recipes/new`, `/(tabs)/recipes/[id]/edit`
Purpose: Create/edit a recipe with live nutrition — the adoption gate; friction here is product death.
Layout: Single scrollable form: title, description, servings, times → ingredient section (rows: search-select + amount + unit; add-row always visible) → sticky live per-serving nutrition summary → steps section (reorderable text rows) → optional image.

States: New/empty → focused title field; Editing → prefilled; Saving → button spinner, form stays interactive; Error → inline per-field messages, save preserved.

Key Interactions:
- Ingredient search inline with results dropdown; no-match tail item "Create '{query}'…" opens compact custom-ingredient sheet, returns selection into the row.
- Any amount/serving change → sticky nutrition summary updates immediately.
- Back with unsaved changes → confirm dialog.

Components Used: `ingredient-search-row`, `nutrition-summary-sticky`, `input-text`, `step-row`, `sheet-create-ingredient`.

### Screen: Shopping List
Route: `/(tabs)/shopping`
Purpose: Shop once from the plan.
Layout: Header (date range, regenerate button) → sections by category → item rows (checkbox, display text) → "Add item" row at bottom. Checked items sink to a collapsed "Done" section.

States: No list yet → explainer + "Generate from this week's plan" (disabled with hint if plan empty); Loading → skeleton rows; Error → retry.

Key Interactions: tap row → check/strikethrough (optimistic); regenerate → confirm sheet explaining preservation semantics; add manual item inline.

Components Used: `list-section`, `row-checkable`, `button-secondary`.

### Screen: Cooking Mode
Route: `/cooking/[recipeId]?portions=n` (modal, full-screen)
Purpose: Hands-on kitchen guidance.
Layout: Step counter ("2/7"), one step in large type centered, prev/next zones (big tap targets, swipe support), persistent bottom bar: ingredients overview sheet toggle + exit. Screen keep-awake active for the screen's lifetime.

States: First/last step → prev/next affordances adapt; final step → "Done cooking" close.

Key Interactions: tap right/left half or swipe → step navigation; ingredients sheet slides over without losing step position.

Components Used: `step-display`, `sheet-ingredients`, `progress-dots`.

### Screen: Week Summary
Route: `/(tabs)/summary`
Purpose: Honest week picture — plan + deviations vs. targets; deviation entry point.
Layout: Week switcher → week totals card (combined vs. targets, calm delta copy) → per-day rows (planned / deviations / combined mini-bars) → deviations list with quick-add FAB.

States: No data → "Plan your week to see how it stacks up"; deviations empty → "Nothing off-plan logged. That's fine either way." (no streak-guilt).

Key Interactions: quick-add → search-or-freeform two-tab sheet (≤15 s path); tap deviation → delete option; tap day row → that day in planner.

Components Used: `card-week-totals`, `row-day-summary`, `sheet-quick-add`, `fab`.

### Flow: Onboarding
Routes: `/(onboarding)/…` (welcome → body → activity → goal → targets)
Purpose: From signup to believable targets in < 2 minutes.
Layout: One question group per screen, progress dots, large touch targets; targets screen shows the four numbers, the one-line derivation ("Based on your stats and muscle-building goal…"), and editable fields behind "Adjust manually".

States: validation inline per field; abandoning mid-flow resumes at last step on next launch.

Key Interactions: numeric inputs with sensible keyboards and unit labels; goal selection as three cards (build / lose / maintain); finish → week planner with starter-pack pointer.

Components Used: `progress-dots`, `input-numeric`, `card-select`, `button-primary`.

### Screen: Auth
Routes: `/(auth)/sign-in`, `/(auth)/sign-up`, `/(auth)/forgot-password`
Layout: Logo, email/password fields, primary CTA, OAuth buttons (Google, Apple on iOS), switch-mode link. Standard states: loading on submit, inline errors ("That email and password don't match — try again or reset your password.").

### Screen: Settings
Route: `/settings`
Purpose: Profile, targets, account lifecycle.
Layout: Sections — Profile (body data, recompute-targets flow per US-002), Targets (view/edit, customized badge), Account (email, sign out, delete account with double confirmation typing "DELETE"), About (version, licenses, privacy policy link, link to GitHub repo).

Components Used: `list-settings-row`, `dialog-confirm-destructive`.

## 9. Auth Implementation

### Auth Flow

Email/password with confirmation email (via Resend SMTP), plus Google OAuth and Apple Sign-In (Apple mandatory on iOS when offering any third-party login). New `auth.users` row → `handle_new_user()` trigger creates `profiles` row → client routes to onboarding until targets exist.

### Provider Configuration

```typescript
// src/lib/supabase.ts
import 'react-native-url-polyfill/auto'
import AsyncStorage from '@react-native-async-storage/async-storage'
import { createClient } from '@supabase/supabase-js'
import { Platform } from 'react-native'
import type { Database } from '@/types/supabase'

export const supabase = createClient<Database>(
  process.env.EXPO_PUBLIC_SUPABASE_URL!,
  process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!,
  {
    auth: {
      storage: Platform.OS === 'web' ? undefined : AsyncStorage,
      autoRefreshToken: true,
      persistSession: true,
      detectSessionInUrl: Platform.OS === 'web',
    },
  }
)
```

Native OAuth: `supabase.auth.signInWithOAuth({ provider, options: { redirectTo: 'tusk://auth-callback', skipBrowserRedirect: true } })` + `expo-web-browser` `openAuthSessionAsync`, then `supabase.auth.setSession` from returned tokens (or `exchangeCodeForSession` with PKCE flow — prefer PKCE). Register `tusk://auth-callback` and web origins in Supabase Auth → URL Configuration. Apple Sign-In on iOS: use `expo-apple-authentication` → `signInWithIdToken`.

### Protected Routes

Expo Router: root layout subscribes to `supabase.auth.onAuthStateChange`; a `SessionProvider` exposes session + profile. Route guards: no session → `(auth)` group; session without completed targets → `(onboarding)`; else `(tabs)`. Implement with `<Redirect>` in group layouts, not per-screen checks.

### User Session Management

Sessions persist via AsyncStorage/localStorage; `autoRefreshToken` handles renewal (call `supabase.auth.startAutoRefresh()`/`stopAutoRefresh()` on AppState foreground/background per Supabase RN guidance). Sign-out clears TanStack Query cache. On 401 from any query → force sign-out with a calm toast.

### Role-Based Access

No roles in MVP — every user is a standard user; RLS ownership policies are the entire authorization model. Starter content (`owner_id IS NULL`) is read-only to all authenticated users; seeding uses the service-role key outside the client.

## 10. Payment Integration

Not applicable — Tusk is a free open community app with no payment provider. If monetization is ever revisited (vision says: don't), mobile IAP via RevenueCat would be the starting point. No payment code, SDKs, or store products in the MVP.

## 11. Edge Cases & Error Handling

### Feature: Ingredient Search & Recipes
| Scenario | Expected Behavior | Priority |
|---|---|---|
| No search results | "Create '{query}'" affordance; never a dead end | P0 |
| Ingredient used by recipes has bad macro data (curation fix) | Global updates propagate; recipes show corrected nutrition (live reference, no snapshot) | P1 |
| Delete custom ingredient used in own recipe | Block with message listing affected recipes (FK RESTRICT) | P0 |
| Recipe with zero ingredients saved | Allowed as draft, but not plannable; planner picker hides it | P1 |
| Amount entered as 0 or negative | Inline validation; save blocked | P0 |
| Image upload fails | Recipe saves without image; toast offers retry | P2 |

### Feature: Weekly Planner
| Scenario | Expected Behavior | Priority |
|---|---|---|
| Optimistic plan mutation fails (network) | Rollback UI change, calm toast with retry | P0 |
| Recipe deleted while planned | `plan_entries` cascade-delete; planner shows slot freed; week totals recompute | P0 |
| Offline open | Cached week renders read-only; mutations disabled with hint | P1 |
| Concurrent edits from two devices | Last-write-wins; fresh load reconciles (no realtime in MVP) | P2 |
| Targets not yet set (edge: skipped onboarding) | Bars render without target lines; banner links to goal setup | P1 |
| Planned day in the past | Fully editable; no lock, no guilt copy | P1 |

### Feature: Shopping List
| Scenario | Expected Behavior | Priority |
|---|---|---|
| Generate with empty plan range | Button disabled + hint; RPC also guards (returns error) | P0 |
| Regenerate after checking items | Checked + manual items preserved; unchecked auto items replaced | P0 |
| Ingredient deleted after list generation | Item survives via denormalized `name` (`ingredient_id` NULL) | P1 |
| Unit-less manual item | Stored as free text, uncategorized section | P2 |

### Feature: Auth & Account
| Scenario | Expected Behavior | Priority |
|---|---|---|
| Token expiry mid-session | Auto-refresh; hard 401 → sign-out with calm toast, return route preserved | P0 |
| Unconfirmed email sign-in | Clear message + resend-confirmation action | P0 |
| OAuth cancelled by user | Return to sign-in silently, no error state | P1 |
| Account deletion | Double confirmation; RPC wipes all rows; local caches cleared; verified by integration test | P0 |
| Password reset link on device without app (web fallback) | Web reset page handles it | P1 |

### Feature: Deviations & Summary
| Scenario | Expected Behavior | Priority |
|---|---|---|
| Free-form deviation without macros | kcal required; macros default 0; summary marks macro totals as estimates ("~") | P1 |
| Deviation on a day with no plan | Valid; day shows deviations-only totals | P1 |
| Referenced recipe later deleted | Denormalized values keep history intact | P1 |

### Cross-cutting
| Scenario | Expected Behavior | Priority |
|---|---|---|
| Supabase unreachable | Global offline banner; cached reads work; writes queue-or-fail visibly | P0 |
| PostHog/Sentry unreachable | Zero user-facing impact (fire-and-forget) | P0 |
| Postgres CHECK violation reaching server (client validation bypassed) | Mapped to friendly field error, reported to Sentry | P1 |

## 12. Dependencies & Integrations

### Core Dependencies

```json
{
  "expo": "sdk (latest)",
  "expo-router": "file-based routing",
  "react": "*", "react-native": "*", "react-native-web": "*", "react-dom": "*",
  "@supabase/supabase-js": "backend client",
  "@react-native-async-storage/async-storage": "auth session storage",
  "react-native-url-polyfill": "supabase-js on native",
  "@tanstack/react-query": "server state + optimistic updates",
  "zod": "input validation",
  "react-hook-form": "forms (with @hookform/resolvers for zod)",
  "expo-keep-awake": "cooking mode",
  "expo-web-browser": "OAuth flows",
  "expo-apple-authentication": "Apple Sign-In (iOS)",
  "expo-image": "recipe images",
  "posthog-react-native": "analytics",
  "@sentry/react-native": "error tracking",
  "date-fns": "week/date math"
}
```

Do not pin versions; install latest compatible via `npx expo install` (Expo resolves RN-compatible versions).

### Development Dependencies

```json
{
  "typescript": "strict mode on",
  "eslint": "with eslint-config-expo",
  "prettier": "formatting",
  "jest + jest-expo": "unit tests (or vitest for pure lib code)",
  "@testing-library/react-native": "component tests",
  "supabase": "CLI — local dev, migrations, type generation"
}
```

### Third-Party Services

| Service | Used for | Tier | Keys / env | Notes |
|---|---|---|---|---|
| Supabase Cloud | DB, auth, storage, RPC | Free | `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY`; service-role key CI-only | EU region; 500 MB DB limit |
| PostHog | Product analytics (funnel events per FR-013) | Free (1M events/mo) | `EXPO_PUBLIC_POSTHOG_API_KEY`, `EXPO_PUBLIC_POSTHOG_HOST` | EU host for GDPR |
| Resend | Auth transactional email via Supabase SMTP | Free (3,000/mo) | API key in Supabase SMTP settings only | Custom domain + DNS (SPF/DKIM) |
| Sentry | Crash/error reporting | Free (5k errors/mo) | `SENTRY_DSN`, `SENTRY_AUTH_TOKEN` (CI) | PII scrubbing on |
| USDA FoodData Central / Open Food Facts | Ingredient seed data (offline pipeline, not runtime) | Free/open | FDC API key for pipeline | Attribution per OFF license (ODbL) in About screen |
| EAS (Expo Application Services) | Builds, submit, OTA updates | Free | Expo account | Paid tier only if build queue hurts |

## 13. Out of Scope

From `docs/product-vision.md` § Explicitly Out of Scope — restated as build boundaries:

- **Recipe sharing / community:** no public recipes, no feeds, no moderation surface. The schema anticipates it (recipes are self-contained rows; `is_starter` shows the shape of shared content) but no visibility field beyond owner/starter ships. Reconsider ~month 4–6.
- **AI recipe generation:** no LLM dependency in MVP. Recipe model must treat any future generated recipe as an ordinary recipe row. Reconsider immediately post-MVP.
- **Barcode / packaged-product import:** no scanner, no OFF runtime lookups. Reconsider when deviation logs show heavy free-form product entry.
- **Non-vegan dietary modes:** `is_vegan` exists on ingredients; no diet filter UI ships. Reconsider at vegan-GTM saturation.
- **Multi-person households:** all data single-user. Post recipe-sharing.
- **Micronutrients:** fiber stored where available; nothing surfaced beyond macros. Reconsider once data pipeline matures.
- **Offline-first sync engine:** cached reads only; no conflict resolution. Reconsider if kitchen/store usage shows real offline pain beyond cached lists.
- **Wearables, glucose, clinical features, restaurant integration:** vision-level non-goals; never in this codebase without a new vision document.

## 14. Open Questions

1. **Ingredient seed source mix.** Options: USDA FDC only (clean data, English-only, US-centric), Open Food Facts only (bilingual, noisy), or curated hybrid. Tradeoff: data quality vs. curation hours vs. German names. **Recommended default:** hand-curated ~500-item CSV in `data/ingredients/`, values verified against FDC, German names added manually — quality is the product's spine; 500 items is 2–3 focused days.
2. **Meal-slot granularity.** Fixed four slots (breakfast/lunch/dinner/snack) vs. user-defined slots. Tradeoff: simplicity vs. flexibility for 2-meal or 5-meal eaters. **Recommended default:** fixed four for MVP; multiple entries per slot already absorb most real patterns.
3. **Week start day.** Monday fixed vs. user setting. **Recommended default:** Monday fixed (EU convention, founder market); add setting only when requested.
4. **Starter-pack recipe authorship.** Founder-written vs. adapted from open sources. Licensing of recipe text matters for an open-source repo. **Recommended default:** founder-written (15–25 recipes is a weekend of writing; Carlo cooks them anyway) — zero licensing ambiguity.
5. **On-target tolerance band.** ±5% kcal assumed in FR/US. Whether protein uses "at least" semantics instead of a band (common for muscle-building). **Recommended default:** kcal ±5%; protein: target-or-above reads as on-target; carbs/fat informational only.
6. **Web deviation parity.** ~~Ship quick-add on web MVP or mobile-only first?~~ **Decided: ship everywhere.** Same codebase, near-free parity — quick-add ships on web + mobile together.
7. **German localization timing.** Bilingual ingredient names are in the schema; full UI i18n is a separate effort. **Recommended default:** English UI for MVP, i18n-ready string layer (e.g. `i18next`) from day one so German follows cheaply.
