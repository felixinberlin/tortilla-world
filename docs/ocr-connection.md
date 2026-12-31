# Connecting Tortilla World to Open Culinary Runtime (OCR)

**Status:** Planned architectural bridge (not yet wired). Written 2026-12-31 so
future work can plug the background culinary rules engine into Tortilla World
without breaking its entity/container architecture or `AGENTS.md` rules.

Full engine-side specification, complete ID tables, and browser-bundling notes
live in the sibling repository:
[`openCulinaryRuntime/TORTILLA_WORLD_CONNECTION.md`](https://github.com/felixinberlin/openCulinaryRuntime/blob/main/TORTILLA_WORLD_CONNECTION.md)
and [`openCulinaryRuntime/SIMULATOR_API.md`](https://github.com/felixinberlin/openCulinaryRuntime/blob/main/SIMULATOR_API.md).

---

## Mental Model: "Grandma First, Machine Deep"

Tortilla World and Open Culinary Runtime are two halves of the same kitchen:

- **Tortilla World (Front of House):** Owns the living kitchen — Zustand world
  state, containers and ordered ownership, drag-and-drop input, workstations,
  animations, timeline scrubbing/replay, Chef Tortilla's gaze and feelings,
  aromatic flavor infusion (`HEAT_TICK`), and DE/EN/ES grammar.
- **Open Culinary Runtime (Invisible Background Rules):** Owns physical
  feasibility, forbidden transitions, conservation of mass (peels, shells,
  composites), cited HACCP food-safety advisories, vessel thermal physics
  (`place.ts`, altitude, smoke points, heat penetration), reachability checks,
  and goal-directed planning.

Components never call OCR directly (**`AGENTS.md` Rule 1**). All OCR calls live
behind a single adapter module (`src/engine/ocrBridge.ts`) invoked only by
**systems** (`src/systems/`) and **engine** helpers (`src/engine/`).

---

## Prerequisite in `openCulinaryRuntime`

`openCulinaryRuntime/src/index.ts` currently re-exports `registry.ts` and
`knowledge-base.ts`, which import `node:fs` and `node:path`. Because Tortilla
World is a **Vite browser app**, connecting the two repos requires adding a
browser-safe entrypoint (`"ocr/browser"` → `src/browser.ts`) in
`openCulinaryRuntime` and loading OCR's `data/**/*.json` via Vite's
`import.meta.glob` (or a bundled JSON manifest) into an in-memory
`KnowledgeBase` singleton kept **outside** Zustand.

---

## Where OCR Plugs Into Tortilla World

| Tortilla World File | Role Today | How OCR Enhances It |
|---|---|---|
| `src/engine/ocrBridge.ts` *(new)* | — | Translates Zustand plain-object `Entity` ↔ OCR `Instance` (keeping OCR `Map`s out of Immer/Zustand), maps IDs/verbs/tools, and falls back cleanly for ingredients OCR does not model yet. |
| `src/engine/ingredientState.ts` & `src/data/catalog/ingredientStateTransitions.json` | Static per-ingredient transitions | Backed by OCR `applyAction` for modeled ingredients (`potato`, `egg`, `onion`, `garlic`, `oil`, `butter`, `milk`, `salt`, `black_pepper`, `flour`, `yolk`/`egg_yolk`, `egg_white`) — gaining forbidden-transition checks and mass-conserving byproducts (`potato_peel`, `egg_shell`, `egg_cracked`). |
| `src/engine/stateEngine.ts` (`processHeatTickInDraft`) | Aromatic flavor infusion on `HEAT_TICK` | Pair each heated container (`pan`, `pot`) with an OCR `PlaceState` (`place.ts`) to track real temperature, boiling/altitude points, and oil smoke-point limits while keeping Tortilla World's flavor infusion intact. |
| `src/systems/recipeRunner/` (`cookHandlers.ts`, `prepHandlers.ts`, `mixHandlers.ts`) | Executes cooking/prep steps | Applies OCR `ExecutionResult` (`destroyed`, `secondaryDestroyed`, `spawned`) via normal world-store container/entity mutations — preserving identity for non-destructive steps (**Rule 3**). |
| `src/systems/actionRecommendations.ts` & `src/systems/emotion/eventEmotionBridge.ts` | Chef Tortilla tips & feelings | Reads OCR `listApplicableActions` reasons (why an action is blocked) and `ExecutionResult.warnings` (e.g. Betanzos runny-egg HACCP advisory) to trigger contextual mascot expressions and cited "Why?" explanations (`query.ts`). |
| `src/systems/recipeValidator.ts` & `src/systems/recipeMatcher.ts` | Recipe checks | Can optionally run OCR `isGoalReachable` ("Can I still save this burned/wrong step?") and `planIntent` ("Show me how" hint mode). |

---

## Watch-Outs for the Adapter (`src/engine/ocrBridge.ts`)

1. **ID mismatches:**
   - Map `yolk` ↔ `egg_yolk`.
   - **Never map `pepper` → `black_pepper`:** in Tortilla World, `pepper` is
     **Bell Pepper (`🫑`)**; black pepper is already `black_pepper`.
   - Map `slice` / `dice` / `mince` → OCR `cut` with `{ shape: ... }`, and
     `big_pan` / `small_pan` → `pan`.
2. **Graceful fallback for unmodeled ingredients:** 12 catalog ingredients
   (`chorizo`, `pepper` [bell pepper], `tomato`, `cheese`, `bread`, `sugar`,
   `rice`, `chicken`, `beef`, `mushroom`, `spinach`, `lemon`) are not yet in
   OCR's `data/entities/`. The adapter must fall back to Tortilla World's own
   catalog rules for them instead of failing.
3. **Keep `Map` out of Zustand:** OCR returns `Map`-based structures that break
   Immer/Redux DevTools/Firestore serialization. Keep `KnowledgeBase` in module
   scope and convert at the `ocrBridge.ts` boundary.
4. **i18n (`de` / `en` / `es`):** OCR's `listApplicableActions` currently
   returns English free-text error messages; translate or wrap them in the
   adapter until OCR exposes typed reason codes.
5. **Container uniqueness (Rule 6):** Tortilla World enforces unique ingredient
   types per container, whereas OCR allows multiple instances (e.g. two eggs in
   one pot). Decide in `ocrBridge.ts` how quantity/stacking maps to OCR
   instances before enabling multi-instance recipes.

---

## Suggested Rollout Order (When Ready)

1. **Browser export in OCR:** Add `src/browser.ts` (`"ocr/browser"`) with zero
   `node:*` imports.
2. **Pure adapter + tests in Tortilla World:** Add `src/engine/ocrBridge.ts`
   and Vitest tests for ID mapping, `pepper` collision safety, and fallback.
3. **Shadow mode:** Run OCR validation in parallel on player actions, logging
   diffs in `ArchitectureVisualizer.tsx` and feeding HACCP advisories to Chef
   Tortilla without blocking existing gameplay.
4. **Live background rules:** Drive workstation affordances with
   `listApplicableActions`, thermal ticks with `place.ts`, and recovery hints
   with `reachability.ts` / `planner.ts`.
