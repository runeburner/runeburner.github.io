# Missing `ARCHITECTURE.md` (Runtime / State / Data-Flow Documentation)

## Summary
The project lacks an architecture document describing how the game actually runs. The codebase is small but has a non-obvious runtime model (React + Redux UI state + mutable singleton simulation + worker-script execution). Without an architecture map, LLMs and contributors are likely to make changes in the wrong layer or break cross-module contracts.

## Impact
- **Wrong-layer edits:** changes may be applied to Redux when they belong in the mutable game runtime (or vice versa).
- **Regression risk in core loop:** small edits in `worker.ts`/action handlers can silently alter tick semantics.
- **Harder debugging:** no single place explains startup, ticking, rendering, and script execution flow.
- **Slower onboarding:** contributors must reverse-engineer system boundaries from code.

## Affected Areas
- Missing root doc (`ARCHITECTURE.md`) or `docs/architecture.md`
- Core runtime modules:
  - `src/main.tsx`
  - `src/Game/worker.ts`
  - `src/Game/game.ts`
  - `src/Game/actionHandlers/*`
  - `src/Game/launch_golem.ts`, `src/Game/RS.ts`, `src/Game/proxy.ts`
  - `src/store/*`
  - `src/Realm/*`
  - `src/World/*`, `src/App/*`

## Evidence (Current Behavior)
- `README.md` only documents local startup; it does not describe architecture.
- Startup side effects are implicit in `src/main.tsx`:
  - imports `./Game/worker` (starts `setInterval` game loop on module load)
  - imports realm modules (registers realms/maps)
  - initializes esbuild and globals
- Simulation state is a mutable singleton (`export const game = freshGame()` in `src/Game/game.ts`), not Redux state.
- UI/app state is in Redux (`src/store/store.ts`), while game simulation is mutated directly.
- The game loop in `src/Game/worker.ts` encodes a specific execution order and action lifecycle contract.
- The script runtime compiles and loads user code dynamically (`src/Game/launch_golem.ts`) and exposes a custom `RS` API.

## What `ARCHITECTURE.md` Should Document (Project-Specific)

### 1) High-level system overview
- Frontend-only browser app (Vite + React + TypeScript)
- Two state domains:
  - **Redux state**: UI/editor/sidebar/manual/modal state (`src/store/*`)
  - **Mutable simulation state**: entities, map plane, actions, resources, workers (`src/Game/game.ts`)
- Game loop runs on a timer and mutates simulation state in place

### 2) Startup / bootstrap flow
Document the actual startup sequence in `src/main.tsx`:
- React root creation and providers (`Provider`, `I18NPicker`)
- Side-effect import of `./Game/worker` (starts ticking immediately)
- Realm imports (`./Realm/tutorial_*`, `./Realm/DevMap`) register realm definitions
- `esbuildInit()` prepares WASM compiler for user scripts
- `SetupGlobals()` installs globals used by scripts/editor/runtime

### 3) Tick loop and frame pipeline
Document `src/Game/worker.ts` in detail:
- Fixed cadence: configured `fps` in `src/Game/worker.ts`, `setInterval(gameTick, 1000 / fps)`
- Per-tick order:
  1. `runGameSelectors()` (sync UI-related selectors/state sampling)
  2. decrement `framesLeft` / bail when paused
  3. run each worker `tick()` and store `lastAction`
  4. action `maker` phase (create/update/remove `ActionProgress`)
  5. action `processor` phase (advance/complete actions, mutate entities/map/resources)
  6. realm completion check (`realm.goals.every(...)`)

### 4) Action system contract
Document `src/types/actions.ts` and `src/Game/actionHandlers/*`:
- Action types (`IDLE`, `MOVE_NEXT_TO`, `MINE`, `SING`, `FADE`, `SMASH`)
- Action vs ActionProgress shape
- Handler tuple contract: `[maker, processor] as const`
- Return semantics:
  - maker: `null` = discard action, `true` = no-op/keep, progress object = set/update
  - processor: `true` = delete action, `false` = continue

### 5) Simulation state model (`src/Game/game.ts`)
Document key fields and responsibilities:
- Realm/session state (`realmId`, `realmCompleted`, `framesLeft`)
- Worker registry (`workers`), entities/actions maps
- Map plane (`bounds`, packed `data` Int32Array)
- Resource/power progression and melody unlocks
- UI-adjacent runtime info (`ui.camera`, `ui.inspectedTile`, `ui.events`)

Also document important methods/invariants:
- `tileAt` / `setTileAt` use `ValuesPerTile` and bounds stride
- FoW updates (`updateFoW`, `canSeeTile`)
- entity queries (`findClosestTile`, `findAllEntities`, etc.)
- golem spawning (`animate`, `golemSpawnCoordinates`)

### 6) Map data representation
Document `src/types/map.ts` and usage patterns:
- `ValuesPerTile = 2`
- `Offset.TILE_ID = 0`, `Offset.FOG_OF_WAR = 1`
- Index formula: `(y * width + x) * ValuesPerTile + offset`
- Bounds/AABB conventions and coordinate expectations (important for pathing and edits)

### 7) Script compilation/execution architecture
Document the user-code path end-to-end:
- Editor/monaco model stores incantation source (`src/store/incantations.ts`, `src/Editor/*`)
- `launchGolem()` awaits esbuild init, transpiles TS to JS
- JS is wrapped in blob URL and imported dynamically
- module must export `tick`
- worker wrapper calls `tick(proxyRS(entity))` each frame
- `RS` implementation/validation in `src/Game/RS.ts` + `src/Game/validation.ts`

Include failure/lifecycle notes (current behavior):
- compile/import failures can reject (see `issues/01`, `issues/02`)
- object URLs / workers need cleanup on realm transitions (see `issues/03`)

### 8) Realm loading and progression flow
Document:
- realm registration/import pattern (`src/Realm/*`, `src/main.tsx` imports)
- map loading (`loadMap`) and entity/resource initialization
- completion checks in worker tick
- reset/transition behavior and known leak risks (`issues/05`)

### 9) UI/rendering data flow
Document how rendering reads state:
- Redux selectors/hooks for UI state (`src/store/hooks.ts`, slices)
- game singleton reads for world/entities/resources (and how updates are surfaced)
- any manual refresh/subscription mechanisms (`src/store/gameRedux.ts`, `issues/08`)

### 10) Known architectural constraints / tech debt (link issues)
Add a short "Current constraints" section linking to:
- `issues/01-golem-spawn-lifecycle-leaks`
- `issues/02-game-tick-unhandled-script-errors`
- `issues/03-realm-load-worker-cleanup-leaks`
- `issues/05-state-leaks-across-realm-transitions`
- `issues/10-codebase-documentation-and-maintainability`

## Suggested Format
- Prefer `ARCHITECTURE.md` at repo root (discoverable) with optional `docs/` deep dives later.
- Include 2-3 small diagrams (ASCII is enough): startup flow, tick pipeline, script execution flow.
- Keep it factual to current code (label "current behavior" vs "desired behavior" when mentioning bugs).

## Suggested Priority
P1 (high ROI). This prevents architectural misunderstandings that cause expensive rework.

## Notes
- This issue complements `11-llm-agent-guide-missing-agents-md`. `AGENTS.md` should be the short operational guide; `ARCHITECTURE.md` should explain how the system works.
