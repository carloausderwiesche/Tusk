# Vision — Tusk

> Captured by the Product Planner skill. This file is the source of truth for
> generating product-vision.md, prd.md, and product-roadmap.md. Edit it directly
> and re-run the Product Planner to regenerate downstream documents.

**Created:** 2026-07-09
**Updated:** 2026-07-09

## Founder

- **Name:** Carlo
- **Expertise:** Software developer
- **Background:** Vegan software developer who wants to get more athletic. Lives the exact problem Tusk solves: planning whole-food vegan meals toward a body-composition goal without spending evenings on spreadsheet macro math. Building the tool he wants to use every week.

## Purpose

- **Who you help:** Health-conscious home cooks who cook with whole foods and have a concrete body-composition or performance goal (build muscle, lose fat, maintain weight). Vegan nutrition is the default optimization at launch.
- **Problem you solve:** Nutrition apps are tracker-first — they put the cognitive burden at the moment of consumption, when decisions are hardest and least reversible. Whole-food cooks face extra friction: recipes must be composed from ingredients (not branded barcodes), macro math is manual and error-prone when scaling or swapping, and planning/shopping/cooking are disconnected workflows spread across notes apps and spreadsheets. Users abandon tracking, over-rely on ultra-processed convenience foods, or drown in admin.
- **Desired transformation:** From reactive logging and nutrition guilt → to intentional weekly planning: a user completes a goal-aligned meal plan in one sitting, shops once from an auto-generated list, cooks with in-app guidance, and only logs deviations. Nutrition becomes intentional, not reactive.
- **Why you:** Carlo is the primary persona — a vegan developer pursuing an athletic goal. He experiences the plan→shop→cook friction weekly and has the software skills to fix it. Founder-user fit is total.

## Product

- **Name:** Tusk
- **One-liner:** Tusk helps health-conscious cooks plan whole-food, goal-aligned meals in advance — so nutrition becomes intentional, not reactive.
- **How it works:** User sets a body-composition goal and receives calorie/macro targets. They build recipes from an ingredient database (or generate them with AI), assign recipes to days and meals for the week, and watch daily macro bars fill toward their targets automatically. One tap turns the plan into a consolidated, quantity-scaled shopping list. Cooking mode walks them through each recipe step by step. Off-plan eating is logged as deviations only — the plan stays the reference frame.
- **Key capabilities:**
  - Goal setting with automatic calorie/macronutrient target calculation
  - Recipe builder on an ingredient-first database, with automatic nutrition math and portion scaling
  - Weekly meal planner that aggregates nutrition against daily/weekly targets in real time
  - Consolidated shopping list generation from the plan, quantities scaled to portions
  - Step-by-step cooking mode and optional deviation logging
- **Platform:** cross-platform
- **Market differentiation:** Tracker-first apps log after eating around a branded-food database; Tusk plans before eating around an ingredient + recipe model. Weekly plan is a proactive blueprint, not a retrospective score. Deviation logging is optional, not expected. Recipes, scaling, and cooking mode are native to the flow, not bolted on. Free open community app — later, users share recipes.
- **Magic moment:** User drags recipes onto the week and watches daily macro bars fill toward their goal — an entire week aligned to targets in one sitting, zero manual math.

## Audience

- **Primary user:** The intentional home cook — health-conscious, willing to invest time in meal preparation, prefers whole foods over ultra-processed products, has a concrete goal (build muscle, lose fat, maintain weight). Served vegan-first at launch: ingredient defaults, recipe suggestions, and macro guidance optimized for plant-based nutrition. Carlo himself is the reference user.
- **Secondary users:**
  - Flexitarian and omnivore users once dietary scope expands (post-MVP)
  - Household planners coordinating meals for more than one person (future)
- **Current alternatives:** Tracker-first apps (MyFitnessPal, Cronometer, Yazio), plus a patchwork of notes apps, spreadsheets, and paper grocery lists for the actual planning/shopping/cooking workflow.
- **Frustrations:** Trackers demand logging every bite after the fact; branded-product databases fit packaged foods, not home cooking from ingredients; macro math for scaled or modified recipes is manual; planning, shopping, and cooking live in disconnected tools.

## Business

- **Revenue model:** free
- **90-day goal:** Carlo plans his own weeks in Tusk every week (personal daily-driver), plus 20–50 real users doing the same. Validate the plan→shop→cook loop works end to end.
- **6-month vision:** Recipe sharing live, small vegan-planning community, published on app stores + web, open-source with first outside contributors. *(AI-suggested default, accepted by founder.)*
- **Constraints:** Solo developer building alongside other commitments; effectively zero budget — stack must run on free tiers. Strong software skills, no dedicated design resource. *(AI-suggested — founder skipped this question.)*
- **Go-to-market:** Share in vegan nutrition and fitness communities (Reddit, Discord, Instagram). Build in public. Open-source repository as credibility and contributor funnel.

## Brand Voice

- **Personality:** Calm coach — encouraging, knowledgeable, never preachy. No diet-culture guilt, ever. The steady training partner who knows the numbers and keeps you moving.
- **Tone of voice:** Plain language, supportive, action-oriented. Example nudge: "Your week is 12 g protein short — want a suggestion?" — never "You failed your target." Example success: "Week planned. All four days within your targets." Deviations are treated as data, not sins: "Logged. Your Thursday now sits 180 kcal over — the week is still on track."

> Visual identity (mood, anti-patterns, design tokens) is deliberately not
> captured here — it lives in docs/design.md, generated by the Design System
> skill from image references.

## Tech Stack

- **App type:** cross-platform
- **Frontend:** Expo / React Native — one TypeScript codebase for iOS, Android, and web (react-native-web); web build doubles as the desktop experience for MVP. Best AI-coding-tool support, over-the-air updates.
- **Backend:** Supabase — PostgreSQL fits the heavily relational domain (ingredients ↔ recipes ↔ plans ↔ targets); open source and self-hostable, matching the open community vision; auth, storage, and realtime included.
- **Database:** Supabase Database (PostgreSQL) — relational integrity for nutrition data, Row Level Security for per-user data, part of the Supabase package.
- **Auth:** Supabase Auth — email/password + OAuth, integrates with Row Level Security, free with Supabase.
- **Payments:** None — free open community app; monetization deliberately out of scope for MVP and foreseeable roadmap.
- **Analytics:** PostHog — free tier covers early volume; React Native SDK; open-source aligns with community ethos.
- **Email:** Resend — transactional email (auth confirmations, password resets) via Supabase SMTP hook; generous free tier.
- **Error tracking:** Sentry — React Native support, free tier sufficient for solo founder; find crashes before users report them.

## Tooling

- **Coding agent:** Claude Code
