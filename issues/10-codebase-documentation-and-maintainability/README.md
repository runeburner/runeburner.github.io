# Codebase Documentation and Maintainability Gaps

## Summary
The project has a creative and fairly modular structure, but several core systems are complex and under-documented (game loop, action lifecycle, pathfinding, map encoding, worker/script execution). There are also a few maintainability smells (magic numbers, naming inconsistencies, global hooks disabled) that will slow iteration as the game grows.

## Impact
- **Higher bug risk during refactors** because system invariants are implicit.
- **Slower onboarding** for contributors (including future you).
- **Harder balancing/debugging** when tuning values are scattered and undocumented.
- **Inconsistent patterns** make it unclear which approach is "correct" in this codebase.

## Affected Areas
- `src/Game/worker.ts` (game loop order and timing)
- `src/Game/game.ts` (state model, lifecycle, map/entity operations)
- `src/Game/actionHandlers/*` (action maker/processor contract)
- `src/Game/path.ts` and map/tile helpers (pathing/movement rules)
- `src/Game/launch_golem.ts` + `src/Game/RS.ts` (script API/runtime contract)
- `src/store/*` (state boundaries between Redux UI state and mutable game state)
- `eslint.config.js`, naming across files

## Evidence / Examples

### 1) Core game loop and action lifecycle are undocumented
`src/Game/worker.ts` defines a non-trivial tick pipeline:
- run selectors
- tick workers (scripts) to get actions
- convert actions into progress (`maker`)
- process progress (`processor`)
- check realm completion

The contract for action "maker/processor" return values is implicit (`null` / `true` / progress object) and easy to misuse.

### 2) Script runtime contract is implicit
The user script system (`src/Game/launch_golem.ts`, `src/Game/RS.ts`, `src/Editor/Editor/api.d.ts`) defines a programmable API, but there is little inline documentation about:
- expected `tick` signature/return
- error handling behavior
- what happens on invalid actions
- lifecycle/ownership of workers and object URLs

### 3) Pathfinding and map representation encode important assumptions
- `path.ts` contains hashing/heap/path reconstruction logic with assumptions about bounds and movement rules.
- `game.ts` uses `ValuesPerTile`/`Offset` and manual indexing into `Int32Array` plane data.
- There are few comments explaining tile data layout and valid coordinate ranges.

### 4) Magic numbers and tuning constants are scattered
Examples:
- fixed vision range / golem stats in `animate()`
- action costs/progress thresholds in handlers (`2`, `10`, etc.)
- hardcoded `donations = 230` in `src/Game/formulas.ts`
- spawn search radius, max golems, default resources in multiple places

This is normal in prototypes, but documenting/tuning points will pay off quickly.

### 5) Naming / consistency issues
- `closeModalByName` in `src/store/monacoModels.ts` (typo / naming mismatch).
- "dummy" entity used as attack target in scripts and code (intent may be unclear to new contributors).
- Some file naming conventions differ (`move_next_to.ts` vs camelCase elsewhere).

### 6) Lint rule suppression reduces maintainability guardrails
`eslint.config.js` disables `react-hooks/rules-of-hooks` globally. That may have been convenient during prototyping, but it removes a key safeguard and makes hook-related regressions easier to introduce.

## Suggested Fix

### A. Add "system contract" comments in key modules
Short, high-value comments (not excessive) for:
- `worker.ts`: tick order and why
- action handler contract (`maker`/`processor` return meanings)
- map data layout (`ValuesPerTile`, offsets, bounds semantics)
- worker lifecycle (create, replace, dispose, revoke URL)

### B. Document the script API/runtime behavior
Add a small developer doc (or README section) covering:
- expected `export const tick` shape
- allowed actions and examples
- failure behavior (compile/runtime errors)
- safety constraints and known limitations

### C. Centralize tuning/constants
Create a config/constants module for gameplay tuning values (or grouped constants per system) so balancing changes are easier and searchable.

### D. Do small naming cleanups opportunistically
Examples:
- rename `closeModalByName` -> `closeModelByName` (with migration in imports)
- clarify entity naming (`DUMMY` vs enemy/target terminology) when touching related systems

### E. Re-enable lint guardrails after fixes
- turn `react-hooks/rules-of-hooks` back on
- fix violations explicitly rather than suppressing globally

### F. Add a lightweight architecture note
A short `docs/architecture.md` (or README section) describing:
- Redux UI state vs mutable game simulation state (`game` singleton)
- render/update flow
- realm loading flow
- script compilation/execution flow

## Suggested Priority
1. Document action/worker/game-loop contracts (highest bug-prevention value)
2. Add architecture/runtime README section
3. Centralize tuning constants
4. Naming cleanups and lint guardrails

## Notes
This issue is intentionally broad; it can be split into smaller tasks (docs, naming cleanup, config/constants extraction) if you want to tackle it incrementally.
