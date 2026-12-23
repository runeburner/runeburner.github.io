# Centralize Gameplay Tuning Constants

## Summary
Gameplay tuning values (tick rate, spawn/vision defaults, action costs/thresholds, formula constants) are scattered across runtime modules. This makes balancing and behavior audits harder, and increases the risk of accidental inconsistencies when changing one system.

This issue is a focused split from `issues/10-codebase-documentation-and-maintainability/README.md` (item C).

## Impact
- **Harder balancing:** tuning knobs are spread across multiple files and layers.
- **Inconsistent changes:** related values may be updated in one place but missed in another.
- **Slower debugging/review:** reviewers must hunt magic numbers to understand intended behavior.
- **Risky refactors:** extracting constants can accidentally change gameplay if not done carefully.

## Affected Areas
- `src/Game/worker.ts` (tick cadence: `fps` / `rate`)
- `src/Game/game.ts` (defaults like lives/resources/vision/spawn radius/FoW radius/camera assumptions)
- `src/Game/actionHandlers/*` (action progress thresholds and per-tick behavior constants)
- `src/Game/formulas.ts` (progression/formula constants such as donation-derived power)
- `src/Realm/*` (realm-specific lives/tuning values where appropriate)

## Evidence (Current Examples)
Examples of scattered tuning/magic values (non-exhaustive):

- `src/Game/worker.ts`: `fps = 30`, `rate = 1 / fps`
- `src/Game/game.ts`: initial `maxGolems = 3`, `visionRange: 5` for animated golems, spawn search radius `3`, initial frames/resources/powers defaults
- `src/Game/actionHandlers/move_next_to.ts` and other handlers: action speed/progress math uses gameplay constants and implicit thresholds
- `src/Game/formulas.ts`: hardcoded `donations = 230` used by `BloodRunePower`
- Realms define `golemLives` and other scenario-specific values inline

Not all of these should become global constants, but there is currently no clear pattern for which values are "tuning knobs" vs. local mechanics.

## Suggested Fix
Centralize *select* tuning constants in a deliberate, domain-scoped way (behavior-preserving).

### Recommended approach
1. **Inventory constants by domain** (small pass, no code changes required first)
   - Tick/cadence
   - Golem defaults/spawn rules
   - Action progression/combat/mining/movement tuning
   - Formula coefficients

2. **Create domain-local constant modules (preferred over one giant config)**
   - Example options (pick one style and keep consistent):
     - `src/Game/tuning.ts` for cross-runtime defaults, plus handler-local constants where specific
     - `src/Game/constants.ts` + `src/Game/actionHandlers/constants.ts` (only if names stay clear)
   - Keep realm-specific numbers in realm definitions when they are content, not engine tuning.

3. **Extract only stable, clearly named values**
   - Good candidates: `GAME_TICK_FPS`, `DEFAULT_GOLEM_VISION_RANGE`, `DEFAULT_GOLEM_SPAWN_RADIUS`, `DEFAULT_MAX_GOLEMS`
   - Avoid premature abstraction for one-off math coefficients unless naming improves clarity.

4. **Preserve values exactly**
   - No balancing changes in the same PR.
   - Add a note in commit/PR that this is a no-behavior-change refactor.

5. **Document the convention**
   - Add a short note (in code or contributing docs) describing where tuning constants belong.

## Scope / Non-Goals
- No gameplay/balance changes.
- No large-scale rewrite of formulas or action handlers.
- No forced centralization of realm content values that are intentionally per-realm.

## Acceptance Criteria
- Commonly reused runtime tuning values are named and located in an obvious place.
- Extracted constants keep the same numeric values and semantics.
- Code reads more clearly at call sites (names explain purpose).
- No behavior changes observed in tests/build.

## Validation
- `npm run lint`
- `npm run test:ci`
- `npm run build`

## Suggested Priority
P3 (useful, but do opportunistically). Best done alongside a related gameplay change to avoid churn-only refactors.

## Notes
- Parent umbrella: `issues/10-codebase-documentation-and-maintainability/README.md`
- Be careful not to mix this with bug fixes in action handlers/pathing; keep diffs behavior-preserving.
