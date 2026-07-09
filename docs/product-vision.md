# Product Vision — Tusk

## 1. Vision & Mission

### Vision Statement

A world where health-conscious cooks decide what to eat before the week begins — where nutrition is intentional, not reactive, and hitting a body-composition goal doesn't require logging every bite or living out of branded-food databases.

### Mission Statement

Tusk centers the weekly meal plan: it automates nutrition math over an ingredient-first recipe model and carries the user from plan to shopping list to cooking without context switching.

### Founder's Why

Carlo is a vegan software developer who wants to get more athletic. That single sentence contains the entire product: he cooks whole foods from ingredients, he has a concrete body-composition goal, and every existing tool makes him choose between logging every bite in a tracker built for barcode-scanning packaged products, or doing macro math by hand in spreadsheets and notes apps.

He has lived the exact failure modes Tusk addresses. Trackers put the cognitive burden at the moment of consumption — when decisions are hardest and least reversible. Recipe scaling breaks the math. Planning, shopping, and cooking live in three disconnected tools. The result is the pattern every intentional cook knows: abandon tracking, drift toward ultra-processed convenience foods that at least have barcodes, or burn evenings on admin instead of cooking.

Carlo is building the tool he will use every single week. That founder-user fit is Tusk's biggest asset: the feedback loop between builder and user is instant, and the product can't drift into features its own creator wouldn't use.

### Core Values

**Plan first, always.** The primary experience is deciding what to eat before the week begins. Every feature decision gets tested against this: does it strengthen the plan as the reference frame, or does it drag the product back toward retrospective tracking? If a feature only makes sense after eating, it's suspect.

**Track deviations only.** Logging exists to capture off-plan consumption — snacks, desserts, the unplanned restaurant meal. It is never required for planned meals. The moment Tusk expects a user to log what they already planned, it has become the thing it was built to replace.

**Whole foods over products.** Ingredients and user-built recipes are first-class citizens of the data model. Packaged products are a supporting import path, never the core. The database design, the search defaults, and the recipe builder all assume the user is cooking, not unwrapping.

**No diet-culture guilt, ever.** Deviations are data, not sins. Copy says "Your Thursday now sits 180 kcal over — the week is still on track," never "You failed your target." This is enforced in every string the product ships.

**Free and open.** Tusk is a free open community app. The repository is public, the stack is self-hostable, and the long-term direction is community recipe sharing. No feature gets designed around a future paywall.

### Strategic Pillars

**The weekly plan is the product.** Goals, recipes, shopping lists, and cooking mode all exist to serve the plan. When two features conflict, the one closer to the planning loop wins.

**Vegan-first, not vegan-only.** Launch optimizes ingredient defaults, recipe suggestions, and macro guidance for plant-based nutrition — protein completeness matters more, B12 and iron awareness matter more. The data model must not hard-code veganism; dietary scope expands later without a rewrite.

**Cooking is the payoff.** The product succeeds when the user is standing in the kitchen following a recipe they planned and shopped for inside Tusk. Anything that breaks the plan → shop → cook chain is a regression, whatever else it adds.

**Ship the loop before widening it.** One user (Carlo) completing the full weekly loop beats ten half-features. Community, sharing, and multi-diet support all wait until the core loop is proven.

### Success Looks Like

Twelve months from now: Tusk is Carlo's untouched weekly habit — Sunday planning session, one shopping trip, cooking mode on the counter all week. Beyond him, a few hundred people plan weeks in Tusk, concentrated in vegan fitness communities where the app spread through Reddit threads and Discord servers. The repository is public with a handful of outside contributors, recipe sharing has shipped in an early form, and the app is on both app stores plus the web. The number that matters: users who complete a weekly plan AND generate a shopping list from it, week after week. Retention of that loop — not installs — is the win condition.

## 2. User Research

### Primary Persona

**Jonas, 29, "the intentional home cook."** Software engineer, vegan for four years, lifts three times a week with a goal of gaining lean muscle. Cooks most evenings from whole ingredients — legumes, tofu, grains, vegetables — and batch-preps on Sundays. High tech comfort: lives in apps, has tried MyFitnessPal (quit after two weeks of scanning-and-searching frustration — half his home-cooked meals weren't in the database as he cooked them), tried Cronometer (better data, same log-every-bite burden), currently runs a Google Sheet with hand-entered macros for his ten staple recipes plus a notes-app grocery list.

Emotionally: mildly frustrated, not desperate. He knows roughly what to eat; what drains him is the weekly admin — re-deriving portions when he scales a recipe from 2 to 5 servings, re-tallying the shopping list, wondering whether his week actually hits ~140 g protein per day. He'd switch to a tool that made Sunday planning take 20 minutes instead of 90 and killed the spreadsheet. What would make him leave: being forced to log meals he already planned, or an ingredient database that fights his cooking style.

### Secondary Personas

**Mara, 34, the fat-loss planner.** Vegetarian-leaning flexitarian, wants to lose 6 kg without misery. Less macro-literate than Jonas — she needs the app to set sensible targets for her rather than tune them herself. She becomes reachable when dietary scope expands past vegan defaults; her existence argues for keeping diet assumptions out of the data model now.

**Ben, 41, the household planner.** Cooks for a family of four with one vegan member. Cares about the plan → shopping list chain more than macros. Future persona — multi-person planning is explicitly post-MVP — but he shows where the product grows once the single-user loop works.

**The community contributor.** A future user who shares recipes and contributes to the open-source repo. They don't shape MVP features, but they shape MVP decisions: public repo, readable code, a recipe model clean enough to make sharing feasible later.

### Jobs To Be Done

**Functional jobs:**
- When Sunday comes, help me assemble a week of meals that hits my calorie and macro targets, so I don't do arithmetic across a spreadsheet.
- When I scale a recipe from 2 to 5 portions or swap chickpeas for lentils, recompute the nutrition instantly and correctly.
- When my week is planned, give me one consolidated shopping list so I shop once and forget nothing.
- When I'm cooking, walk me through the recipe hands-free-ish so I don't scroll a blog post with wet hands.
- When I eat off-plan, let me record it in ten seconds and show me what it means for the week — nothing more.

**Emotional jobs:**
- Make me feel in control of my nutrition without feeling policed by it.
- Replace vague guilt ("did I eat enough protein this week?") with calm certainty ("the week is planned and on target").

**Social jobs:**
- Let me be the person who has their nutrition handled — competent, not obsessive. Someday: the person whose recipes other people cook.

### Pain Points

1. **Manual macro math on home-cooked recipes** — every week, high severity. Scaling portions or swapping ingredients breaks hand-calculated numbers; users either redo the math or stop trusting it. Current workaround: spreadsheets, or giving up on precision.
2. **Tracker databases fight whole-food cooking** — every logging attempt, high severity. Branded-product databases mismatch home cooking; entering a homemade dahl means assembling it ingredient-by-ingredient at meal time, the worst possible moment. Workaround: log approximations (corrupting the data) or quit.
3. **Planning, shopping, cooking are disconnected** — weekly, medium-high severity. Plan in notes, shop from a second list, cook from a browser tab. Transcription errors and forgotten ingredients are routine. Workaround: discipline, which decays.
4. **Log-every-bite burden** — daily for tracker users, medium severity. The daily tax that makes users abandon tracking entirely; abandonment usually takes the goal down with it.
5. **No forward-looking view of the week** — weekly, medium severity. Trackers score days after the fact; nothing shows whether the *upcoming* week hits targets. Workaround: none — this view essentially doesn't exist in tracker-first tools, which is Tusk's opening.

### Current Alternatives & Competitive Landscape

**MyFitnessPal / Yazio (tracker-first, consumer):** Excellent branded-food databases, barcode scanning, huge communities. Fall short exactly where Tusk's audience lives: home-cooked recipe entry is tedious, planning is an afterthought bolted onto a logging core, and free tiers push ads and paywalls. Switching cost for our audience is low — they're already half-abandoned.

**Cronometer (tracker-first, data-serious):** Best-in-class micronutrient data, respected by the nutrition-literate. Still tracker-first: the burden sits at consumption time, and weekly forward planning is weak. Its data seriousness is worth respecting — Tusk's audience overlaps with people who check Cronometer's numbers.

**Mealime / Eat This Much (planner-adjacent):** Closest in spirit. Eat This Much auto-generates plans to calorie targets but leans on its own recipe catalog and feels like an algorithm feeding you; Mealime plans and generates shopping lists but has shallow macro/goal support. Neither treats user-built recipes plus goal-driven macro aggregation as the core. This is the gap Tusk occupies — but these products prove demand and will be the comparison point.

**Spreadsheets + notes apps (the real competitor):** What the primary persona actually uses. Infinitely flexible, zero cost, fully trusted numbers — because the user entered them. Falls short on scaling math, consolidation, and any kitchen experience. Tusk must beat the spreadsheet's trustworthiness, not just its ergonomics: users must be able to see and believe the nutrition numbers.

**Do nothing / intuition:** The default alternative. Cook well, guess the macros, accept slow progress toward the goal. Tusk wins against this only if planning costs less than 30 minutes a week — otherwise doing nothing rationally wins.

### Key Assumptions to Validate

1. **We assume users will plan a full week in advance** because the founder does. Many people plan 2–3 days or decide day-of. *Validate:* watch whether early users fill whole weeks or partial ones; make partial-week planning first-class if the data says so.
2. **We assume deviation-only logging is enough feedback** for users to feel on track. Some may want confirmation of planned meals ("did I actually eat this?"). *Validate:* interview the first 20 users about whether the week summary feels trustworthy without meal check-offs.
3. **We assume an ingredient database with solid vegan coverage can be sourced or built at MVP quality** (data licensing, completeness, German + English food items). *Validate:* prototype against Open Food Facts / USDA FoodData Central before committing the data model. This is the biggest technical-market risk in the product.
4. **We assume the magic moment (macro bars filling as you plan) is achievable in a first session** — which requires goal setup plus at least a few recipes to exist within ~20 minutes of signup. *Validate:* time-to-first-planned-week in early testing; if it exceeds one session, seed starter recipes.
5. **We assume vegan-first narrows the audience acceptably** rather than fatally. *Validate:* GTM response in vegan fitness communities; if reach stalls, dietary expansion moves up the roadmap.
6. **We assume free-with-no-monetization doesn't undermine trust** ("what's the catch?") and that free-tier infrastructure survives early growth. *Validate:* Supabase/PostHog free-tier headroom at 100 weekly actives; open-source repo as the trust answer.
7. **We assume users will cook from their phone** in cooking mode rather than reverting to the original recipe source. *Validate:* cooking-mode usage per planned recipe.

### User Journey Map

**Awareness:** Jonas sees Tusk in a vegan-fitness subreddit thread — "plan-first nutrition app, open source, vegan defaults." The open repo and no-paywall framing disarm his tracker fatigue. Emotion: skeptical curiosity ("another nutrition app...") softened by the community context.

**Consideration:** He skims the README and store listing. The pitch that hooks: *plan before eating, log only deviations.* Friction point: he wonders if his staple recipes will be painful to enter — recipe-entry cost is the adoption gate.

**First use:** He sets his goal (build muscle), gets calorie/macro targets with a plain-language explanation, and enters two of his staple recipes from the ingredient database. Friction: ingredient search must not miss tofu, tempeh, nutritional yeast, red lentils. Emotion: cautious engagement — the numbers appearing automatically as he builds the recipe is the first small win.

**Magic moment:** He assigns recipes to the week and watches daily macro bars fill toward his targets. The whole week snaps into a picture: Tuesday is short on protein, so he swaps in the tempeh bowl and the bar closes. Ninety spreadsheet-minutes just became five. Emotion: "oh — this is what those trackers should have been."

**Habit formation:** Sunday becomes a 20-minute Tusk session ending in one tap: the shopping list. He shops once, cooks from cooking mode on weeknights, and logs the Friday beers as a deviation without guilt. The week summary tells him he's on track without him logging a single planned meal. Friction to watch: mid-week plan changes must be effortless, or the plan diverges from reality and trust decays.

**Advocacy:** Three weeks in, he posts his week screenshot in the same subreddit he found Tusk in. Later, recipe sharing turns that advocacy into content inside the product.

## 3. Product Strategy

### Product Principles

1. **The plan is the reference frame.** Every screen answers "what does this mean for my week?" — never "what did you fail to log?"
2. **Nutrition math is invisible and trustworthy.** The user never computes; the user can always inspect. Every aggregated number can be traced back to ingredients and portions in two taps.
3. **Recipe entry cost is the adoption gate — treat it as such.** Every stroke of friction in building a recipe multiplies across the funnel. Ingredient search, defaults, and AI assistance all serve this.
4. **Calm coach in every string.** Encouraging, knowledgeable, never preachy. Shortfalls get suggestions, not judgments.
5. **Vegan-optimized defaults, diet-agnostic bones.** Vegan users get a tuned experience now; the schema never assumes it forever.
6. **Do less, connected — not more, scattered.** A smaller feature set that completes the plan → shop → cook chain beats a broader one with gaps in the chain.

### Market Differentiation

The nutrition-app market is crowded but almost uniformly tracker-first: the core object is the *food log entry*, the core moment is *after eating*, and the core data asset is a *branded-product database*. That architecture serves packaged-food consumers and accountability-driven trackers. It structurally underserves people who cook whole foods toward a goal — their meals don't exist in product databases, their decisions happen days before consumption, and their unit of thought is the recipe, not the barcode.

Tusk inverts all three: the core object is the *weekly plan*, the core moment is *before the week begins*, and the core data asset is the *ingredient + user-recipe model*. Planner-adjacent competitors (Eat This Much, Mealime) prove the demand but stop short — they either generate plans from their own catalogs (removing user agency) or plan without serious goal/macro support. Nobody owns "plan your own real cooking against your macro targets."

This position is defensible in a specific way: tracker-first incumbents can't follow without abandoning their architecture and their monetization (branded databases and logging streaks are their moat and their engagement engine). The free open-source community model deepens the moat — a shared recipe commons built by whole-food cooks is an asset no ad-funded tracker will replicate. The risk isn't imitation; it's audience size, which is why vegan fitness communities — dense, underserved, highly online — are the beachhead.

### Magic Moment Design

**The moment:** the user drags recipes onto the week and watches daily macro bars fill toward their goal — a whole week aligned to targets in one sitting, zero manual math.

For this to fire reliably, three things must be true before the user reaches the planner:

1. **Targets exist** — goal setup must take under two minutes and produce calorie/protein/carb/fat targets with a one-line explanation the user believes.
2. **Recipes exist** — the user needs 3+ recipes available in their first session. Their own entry must be fast (excellent ingredient search, live nutrition as they build), and a small set of quality vegan starter recipes must ship with the app so the planner is never empty. AI recipe generation reinforces this but must not be the load-bearing path in the MVP.
3. **Feedback is instant** — macro aggregation updates live as recipes land on days. No save-then-recalculate. This is a hard UX requirement that shapes the data flow architecture.

**Shortest path to magic:** signup → goal setup (2 min) → browse starter recipes / add one of your own (5–10 min) → plan 3 days (5 min) → bars fill. Under 20 minutes, one session. Time-to-magic-moment is the metric the onboarding funnel optimizes.

### MVP Definition

Buildable in 4–8 weeks by a solo developer with AI coding tools. Each feature earns its place by serving the magic moment or completing the plan → shop → cook chain.

1. **Goal setup & macro targets.** User enters body data, activity level, and intent (build muscle / lose fat / maintain); Tusk computes calorie and macro targets using standard formulas (Mifflin-St Jeor + goal adjustment), editable by hand. *Done:* a new user has believable targets in under two minutes and can override them.
2. **Ingredient database (vegan-focused seed).** Searchable ingredient set with per-100g macros/calories, seeded from open data (Open Food Facts / USDA FDC), curated for vegan staples. *Done:* the top ~500 whole-food vegan ingredients resolve on first search with correct macros.
3. **Recipe builder.** Compose recipes from ingredients with amounts, servings, and steps; nutrition per serving computes live; portion scaling recomputes everything. *Done:* entering a 8-ingredient recipe takes under three minutes and the numbers survive scaling.
4. **Weekly planner with live macro aggregation.** Assign recipes (with portion counts) to day + meal slots; daily and weekly macro bars update instantly against targets. The magic-moment screen. *Done:* planning three days shows accurate live bars; swapping a recipe updates them without a save step.
5. **Shopping list generation.** One tap consolidates the week's ingredients across recipes, scaled to portions, grouped by category, with check-off. *Done:* the list matches the plan exactly and survives mid-week plan edits.
6. **Cooking mode.** Step-by-step recipe view with scaled quantities, large type, screen kept awake. *Done:* a recipe can be cooked start-to-finish without touching the original source.
7. **Deviation logging & week summary.** Quick-add off-plan items (search ingredient/recipe or free-form calorie estimate); week view shows plan vs. plan+deviations against targets. *Done:* logging a deviation takes under 15 seconds and the weekly picture updates honestly, in calm-coach language.
8. **Accounts & sync.** Supabase auth (email + OAuth); data syncs across mobile and web. *Done:* plan created on phone appears on web.
9. **Starter recipe pack.** 15–25 quality vegan recipes shipped in-app so the planner is never empty on day one. *Done:* a user who enters zero recipes can still plan a full week.

### Explicitly Out of Scope

- **Recipe sharing / community features.** The stated future direction, and the most tempting cut to un-cut — the whole "open community" identity points here. Deferred because sharing needs moderation, licensing hygiene, and a proven single-player loop first; sharing a recipe model that then has to change is a migration nightmare. *Reconsider:* first release after the core loop shows retention (~month 4–6).
- **AI recipe generation.** In the vision narrative and genuinely valuable (it attacks recipe-entry cost), but it adds an LLM dependency, cost surface, and quality-control problem to the MVP. The starter pack plus a fast recipe builder covers the cold start. *Reconsider:* immediately post-MVP; design the recipe model so generated recipes are ordinary recipes.
- **Barcode / packaged-product import.** Explicitly a *supporting* path in the vision, and tracker apps do it better. Deviation logging covers the packaged-food gap adequately for v1. *Reconsider:* when deviation logs show heavy free-form product entry.
- **Non-vegan dietary modes.** The bones stay diet-agnostic, but omnivore ingredient curation, recipe packs, and guidance are deferred. *Reconsider:* when vegan-community GTM saturates or demand is loud (~6 months).
- **Multi-person / household planning.** Real future value (persona Ben), heavy data-model implications (portions per person, shared plans). *Reconsider:* post recipe-sharing.
- **Micronutrient tracking (B12, iron, omega-3).** Especially relevant for vegans and a real differentiator later — but it multiplies data-quality requirements on the ingredient database. MVP tracks calories + macros only. *Reconsider:* once the ingredient data pipeline is solid.
- **Wearables, glucose, medical anything.** Vision-level non-goals. Not revisited.

### Feature Priority (MoSCoW)

**Must have:** goal setup & targets; ingredient database; recipe builder with live nutrition + scaling; weekly planner with live macro aggregation; shopping list generation; accounts & sync; starter recipe pack.

**Should have:** cooking mode; deviation logging & week summary. (Both are in the MVP definition; if the 8-week window compresses, these two ship in the fast-follow release — the magic moment doesn't depend on them.)

**Could have:** AI recipe generation; barcode import for deviations; micronutrient display where data exists; recipe import from URLs.

**Won't have (this time):** recipe sharing & community; multi-person households; non-vegan modes; social feeds; restaurant/delivery integration; clinical nutrition features; wearable integrations.

### Core User Flows

**Flow 1 — Plan the week (magic moment).** *Trigger:* Sunday planning session. *Steps:* open week view → targets visible per day → browse recipes (own + starter) → assign recipe + portion count to day/meal slots → macro bars update live → adjust until days sit in range. *Outcome:* a complete, goal-aligned week. *Success:* full week planned in under 20 minutes; every daily bar within the user's tolerance band; zero manual calculations.

**Flow 2 — Build a recipe.** *Trigger:* user wants a staple meal in Tusk. *Steps:* new recipe → name + servings → search and add ingredients with amounts (live per-serving nutrition accumulating in view) → add steps → save. *Outcome:* a reusable recipe with trusted numbers. *Success:* under 3 minutes for a typical recipe; first-search hit rate on vegan staples >90%; scaling to any serving count stays correct.

**Flow 3 — Shop and cook.** *Trigger:* plan complete / weeknight dinner. *Steps:* generate shopping list → check items off in store → evening: open today's meal → cooking mode → step through with scaled quantities. *Outcome:* the plan physically executed. *Success:* zero missing ingredients attributable to the list; recipe cooked without opening any other app.

**Flow 4 — Log a deviation.** *Trigger:* off-plan eating. *Steps:* quick-add → search item or estimate calories → confirm. *Outcome:* week summary reflects reality, calmly. *Success:* under 15 seconds; user reads impact in plan-relative terms ("Thursday +180 kcal, week still on track").

### Success Metrics

**Primary metric — Weekly Planning Loop completions:** distinct users who, in a given week, complete a plan covering ≥4 days AND generate a shopping list from it. This single number captures the product's entire thesis. *Good:* 20 loop-completing users by day 90. *Great:* 50, matching the 90-day goal's upper bound.

**Secondary metrics:** week-over-week loop retention (user completes the loop in consecutive weeks — *good:* 40%, *great:* 60%); time-to-magic-moment (signup → first 3-day plan — *good:* one session / <30 min, *great:* <20 min); recipe-entry funnel (started → saved recipes — *good:* 70% completion); cooking-mode opens per planned dinner (*good:* 30%, *great:* 50%).

**Leading indicators:** ingredient search first-hit rate (>90% target — leading indicator for recipe-entry completion); goal-setup completion rate; starter-recipe usage in first plans (high usage = cold-start problem is real and being absorbed correctly); Carlo's own unbroken streak of weekly plans (if the founder skips a week, something is wrong — investigate before any other metric).

### Risks

1. **Ingredient data quality (high likelihood, high impact).** Open datasets are inconsistent — wrong macros destroy the product's one non-negotiable asset: trusted numbers. *Mitigation:* curate the seed set of ~500 vegan staples by hand against USDA FDC; make every number user-inspectable; treat data curation as a first-class MVP task, not an import script.
2. **Recipe-entry friction kills adoption (high likelihood, high impact).** If entering staples feels like work, users never reach the planner. *Mitigation:* obsess over ingredient search; ship the starter pack; measure the entry funnel from day one; fast-follow with AI generation and URL import.
3. **Weekly planning is a minority behavior (medium likelihood, high impact).** Users may plan 2–3 days, not seven. *Mitigation:* partial-week plans are first-class from the start; the loop metric counts ≥4 days, not 7; watch actual behavior and adapt.
4. **Solo-founder scope creep (high likelihood, medium impact).** Nine MVP features is already ambitious for 4–8 weeks. *Mitigation:* the MoSCoW split marks cooking mode + deviation logging as the compressible layer; the roadmap sequences the magic moment first.
5. **Vegan-first ceiling (medium likelihood, medium impact).** The beachhead may be too small to sustain community momentum. *Mitigation:* diet-agnostic data model keeps expansion cheap; GTM response is the validation signal; expansion is a curation task, not a rebuild.
6. **Free-tier infrastructure limits (low likelihood short-term, medium impact).** Supabase/PostHog free tiers cap out under growth, and there's no revenue to absorb costs. *Mitigation:* self-hostable stack by design; costs stay near zero at MVP scale; community/donation options exist later precisely because the project is open source.
7. **Trust deficit of a free app (low likelihood, low-medium impact).** "What's the catch?" *Mitigation:* public repository, plain privacy stance, no ads ever — the open-source posture is the answer.
8. **Founder motivation decay (low likelihood, high impact).** Solo side projects die quietly. *Mitigation:* the founder is the primary user — the product pays him back weekly; building in public creates external momentum; the 90-day goal is deliberately personal ("my own daily driver") rather than a vanity number.

## 4. Brand Strategy

### Positioning Statement

For health-conscious home cooks who want to eat intentionally toward a body-composition goal, Tusk is the meal-planning app that centers the weekly plan, automates nutrition math over real ingredients, and connects planning to shopping and cooking. Unlike tracker-first apps that make you log every bite against a branded-food database, Tusk has you decide before the week begins — and only log what deviates.

### Brand Personality

Tusk is the calm coach: the training partner who knows the numbers cold and never makes you feel bad about them. In conversation, they explain *why* your protein target is what it is, in one plain sentence, and stop. When you come up short, they offer the fix before you've finished feeling guilty — "12 g short, the tempeh bowl covers it." They'd wear a well-worn hoodie, not a branded athleisure set. They cook, actually cook, and respect that you do too.

What they'd never do: shame a missed target, gamify guilt with streaks and red numbers, use exclamation-point cheerleading ("You crushed it!!"), preach diet ideology, or hide a number behind vagueness. The mammoth mascot fits — steady, strong, herbivorous, unbothered.

### Voice & Tone Guide

The voice is constant: plain, warm, numerate, brief. The tone flexes by context — more instructional in onboarding, more matter-of-fact in errors, quietest in success.

| Context | DO | DON'T |
|---|---|---|
| Onboarding | "Based on your goal, aim for about 2,600 kcal and 140 g protein a day. Here's how we got that — and you can change it anytime." | "Let's crush your fitness journey! We've calculated your personalized plan!" |
| Error states | "Couldn't find that ingredient. Try a simpler name — 'lentils' instead of 'red split lentils, dried'." | "Oops! Something went wrong! 😱" |
| Empty states | "Nothing planned yet this week. Add a recipe to Monday to get started — or grab one from the starter pack." | "Your week is empty. You haven't planned any meals." |
| Success messages | "Week planned. All five days within your targets." | "AMAZING! You're a meal-planning SUPERSTAR! 🎉🎉" |
| Deviation logged | "Logged. Thursday now sits 180 kcal over — the week is still on track." | "Uh oh, you went over your budget. Try to do better tomorrow!" |
| Shortfall nudge | "Your week is 12 g protein short per day — want a suggestion?" | "Warning: You failed to meet your protein target." |
| Marketing copy | "Plan your week. Shop once. Cook with confidence. Free and open source." | "The revolutionary AI-powered nutrition ecosystem for optimal wellness." |

### Messaging Framework

**Tagline:** *Plan first. Eat with intention.*

**Homepage headline:** "Decide what to eat before the week begins — Tusk does the macro math."

**Value propositions:**
1. **Your week, aligned to your goal** — assign real recipes to real days and watch macro targets fill, no arithmetic.
2. **Built for cooking, not scanning** — ingredients and your own recipes are the core, not a barcode database.
3. **Plan → shop → cook, one thread** — a consolidated shopping list and step-by-step cooking mode come free with the plan.

**Feature descriptions (voice samples):** Goal setup: "Tell Tusk your goal — build, cut, or maintain — and get honest calorie and macro targets you can inspect and adjust." Planner: "Drag recipes onto your week. The bars fill. That's the math done." Shopping list: "One tap turns the week into a shopping list, scaled and sorted." Deviations: "Ate off-plan? Log it in ten seconds. The plan stays your reference — no guilt, just the picture."

**Objection handlers:** *"Another tracker?"* — No. You don't log planned meals in Tusk, ever. You plan, then only note what deviated. *"Is my food even in the database?"* — Tusk is ingredient-first: tofu, lentils, oats — the things you actually cook with, not 40 brands of protein bar. *"What's the catch if it's free?"* — It's open source. The code is public, there are no ads, and your data isn't the product. *"I'm not vegan."* — Tusk launches vegan-optimized, and wider dietary support is on the roadmap; the planning engine doesn't care what you cook.

### Elevator Pitches

**5-second:** Tusk is a free, open-source app that plans your week of meals to hit your macros — you cook, it does the math.

**30-second:** Nutrition apps make you log everything after you eat it, against databases full of packaged products. Tusk flips that: set your goal, build recipes from real ingredients, plan your week, and watch your macro targets fill as you go. One tap makes the shopping list; cooking mode walks you through each meal. You only log what deviates from the plan. Free, open source, vegan-optimized at launch.

**2-minute:** People who cook whole foods toward a fitness goal are stuck between two bad options. Trackers like MyFitnessPal put the work at the worst moment — after eating — and their branded-food databases fight anyone who cooks from ingredients. So people fall back to spreadsheets and notes apps: manual macro math, hand-tallied grocery lists, recipes in browser tabs. Most eventually give up on precision entirely.

Tusk is plan-first. You set a body-composition goal — build muscle, lose fat, maintain — and get calorie and macro targets. You build recipes from an ingredient database, and the nutrition math happens live, surviving any portion scaling or swap. Then the core experience: you assign recipes to your week and watch daily macro bars fill toward your targets. A week of intentional eating, planned in twenty minutes. The plan becomes a consolidated shopping list, then step-by-step cooking guidance. Off-plan eating gets logged as a deviation in seconds — the plan stays the reference frame, so there's no logging treadmill and no guilt mechanics.

Why now, why us: I'm a vegan developer chasing an athletic goal — I am the user, and I build this because I need it every Sunday. It's free and open source, starting with the vegan fitness community, growing toward shared recipes and an open food-planning commons. The ask: try planning one week in it.

### Competitive Differentiation Narrative

Every major nutrition app is built on the same chassis: a branded-food database, a daily log, and a retrospective score. That chassis is why they all fail the same user — the person who cooks. MyFitnessPal and Yazio optimize for scanning packages; Cronometer optimizes for data depth on the same log-after-eating model; meal planners like Mealime and Eat This Much either skip serious macro goals or generate plans from their own catalogs, taking the user's actual cooking out of the loop. The gap is structural, not incremental: nobody makes *your own recipes, planned against your own targets, before the week begins* the center of the product. Tusk is built on that inverted chassis — ingredient-first data, plan-first workflow, deviation-only logging — and wraps it in an open-source, community-owned model that ad-funded trackers can't copy without dismantling their own business. The incumbents own the moment after you eat. Tusk owns the moment you decide.

## 5. Visual Design

Visual design tokens (colors, typography, spacing, components, motion) live in `docs/design.md`. If that file does not yet exist, run the Design System skill with image references to generate it before building.
