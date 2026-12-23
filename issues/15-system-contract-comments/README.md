# Add System-Contract Comments in Core Runtime Modules

## Summary
Core runtime modules encode important contracts (tick ordering, action handler return semantics, packed map layout, and script worker lifecycle) but the contracts are mostly implicit. This makes safe refactors harder and increases the chance of subtle gameplay regressions.

This issue is a focused split from `issues/10-codebase-documentation-and-maintainability/README.md` (item A: "Add \"system contract\" comments in key modules").

## Impact
- **Higher refactor risk:** small edits can silently break tick order or action lifecycle behavior.
- **Easy-to-miss invariants:** packed map indexing and bounds assumptions are easy to misuse during feature work.
- **Onboarding friction:** contributors/LLMs must infer contracts from multiple files instead of reading the local contract at the hotspot.
- **Doc/code drift risk:** architecture docs exist, but the highest-risk code sites do not point back to them.

## Affected Areas
- `src/Game/worker.ts` (game tick order and action dispatch)
- `src/types/actions.ts` (action/progress shapes and handler contract typing)
- `src/Game/actionHandlers/*` (maker/processor return-value semantics)
- `src/types/map.ts` and map read/write call sites (`src/Game/game.ts`, `src/Realm/Realms.ts`, `src/World/World/Render/Tile.ts`, `src/Game/path.ts`)
- `src/Game/launch_golem.ts` and `src/Game/game.ts` (`animate`) (script/worker lifecycle)

## Evidence (Current Behavior)

### 1) Tick pipeline contract is implicit
`src/Game/worker.ts` implements a specific per-tick order:
- `runGameSelectors()`
- pause/no-realm gates (`framesLeft`, `realmId`)
- worker ticks (`worker.tick()` stored in `lastAction`)
- maker phase (convert action -> `ActionProgress | true | null`)
- processor phase (advance/delete progress)
- realm completion check

The code is correct-shaped but has no local contract comment explaining why this order matters or what each return value means.

### 2) Action maker/processor return semantics are only encoded by behavior
`src/Game/worker.ts` interprets maker results as:
- `null` => delete action (`game.actions.delete(a.id)`)
- `true` => keep existing progress unchanged
- object => set/update progress (`game.actions.set(a.id, p)`)

Processor results are interpreted as:
- `true` => delete action/progress
- `false` => keep

`src/types/actions.ts` defines shapes, but the return-value contract is not stated where handlers are authored/wired.

### 3) Packed map layout is documented by constants but not by indexing contract
`src/types/map.ts` defines `ValuesPerTile = 2` and `Offset` (`TILE_ID`, `FOG_OF_WAR`), but the indexing formula and bounds expectations are repeated across runtime/rendering/pathing code (e.g. `src/Game/game.ts`, `src/Game/path.ts`, `src/World/World/Render/Tile.ts`, `src/Realm/Realms.ts`). A small local contract comment would reduce off-by-one/bounds mistakes.

### 4) Script worker lifecycle has known caveats but no local lifecycle note
`src/Game/launch_golem.ts` creates a blob URL, dynamic-imports a transpiled module, requires a `tick` export, then pushes a worker into `game.workers`. `src/Game/game.ts` (`animate`) allocates entity/lives before awaiting launch. Cleanup/lifecycle caveats are tracked in issues, but the code sites themselves do not summarize the contract/caveats.

## Suggested Fix
Add short, factual "contract" comments (not behavior changes) at the hotspots:

1. **`src/Game/worker.ts`**
   - Add a top-of-file or `gameTick` comment describing tick order and why.
   - Add a brief comment at maker/processor dispatch explaining return semantics.
   - Cross-link `ARCHITECTURE.md` / `src/types/actions.ts` for the canonical contract.

2. **`src/types/actions.ts`**
   - Add a short comment describing the `ActionHandler` tuple contract (`[maker, processor]`) and the meaning of maker/processor return values.

3. **`src/types/map.ts` (and optionally one representative call site)**
   - Document packed tile layout: index = `(y * width + x) * ValuesPerTile + offset`.
   - Note that `bounds` is the AABB used by map code and that callers must stay within bounds (current code assumes valid coordinates).

4. **`src/Game/launch_golem.ts` / `src/Game/game.ts` (`animate`)**
   - Document current lifecycle: transpile -> blob import -> require `tick` -> push worker; entity/lives allocation timing; object URL ownership.
   - Add brief "current caveat" notes linking `issues/01-*` and `issues/03-*` (do not claim fixed behavior).

5. **Optional (only if touching nearby): `src/Game/path.ts`**
   - Add a note about coordinate hashing assumptions / bounds checks (defer functional fixes to issue #04).

## Scope / Non-Goals
- No gameplay behavior changes.
- No API changes.
- No refactor of action dispatch or map representation.
- Do not "fix" unrelated bugs while documenting; describe current behavior and link the relevant issue.

## Acceptance Criteria
- Contract comments exist at the modules listed above.
- Comments match actual code behavior and existing docs (`AGENTS.md`, `ARCHITECTURE.md`, `docs/script-api.md`).
- No runtime logic changes (diff should be comments/docstrings only, except maybe minimal type-adjacent formatting if unavoidable).

## Validation
- `npm run lint`
- `npm run build` (optional but safe if touching TS files widely; should still pass)

## Suggested Priority
P1 (high value, low risk). This reduces regressions in the most fragile runtime paths.

## Notes
- Parent umbrella: `issues/10-codebase-documentation-and-maintainability/README.md`
- Related: `issues/11-llm-agent-guide-missing-agents-md/README.md`, `issues/12-architecture-doc-missing/README.md`, `issues/13-script-runtime-api-contract-doc-missing/README.md`
