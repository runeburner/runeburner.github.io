# AGENTS.md — Working Guide for Runeburner

Concise, project-specific instructions for coding agents and contributors. Read this before editing gameplay or runtime code; the source files are the source of truth. For the contribution workflow see [CONTRIBUTING.md](./CONTRIBUTING.md); for system design see [ARCHITECTURE.md](./ARCHITECTURE.md).

## Project overview

"Runeburner" is a frontend-only browser game (Vite + React + TypeScript). Core loop: edit an incantation (a TypeScript user script) in the Monaco editor -> animate a golem -> a fixed-rate timer ticks golem scripts and resolves actions against mutable simulation state -> when every goal of the active realm passes, the realm is marked complete -> React UI observes that state via `useGameSelector`. The player's objective is to script golems so their actions satisfy the active realm's goals.

## Commands

- `npm ci` - install dependencies
- `npm run dev` - Vite dev server at `http://localhost:5173/`
- `npm run lint` - ESLint on `**/*.{ts,tsx}` only; enforces `@typescript-eslint/explicit-function-return-type` (Markdown is not checked)
- `npm run build` - `tsc -b && vite build`
- `npm run test:dev` - Vitest in browser mode (Playwright Chromium)
- `npm run test:ci` - Vitest run, headless Chromium with coverage

Tests require Playwright's Chromium browser to be installed.

## Repo map

- `src/Game/` - simulation runtime: `game.ts` (state), `worker.ts` (tick loop), `actionHandlers/*`, `path.ts`, `RS.ts`, `proxy.ts`, `launch_golem.ts`, `esbuild.ts`, `validation.ts`, `heap.ts`
- `src/store/` - Redux UI/editor state (`store.ts`, `incantations.ts`, `inspection.ts`, `manual.ts`, `monacoModels.ts`, `sidebar.ts`, `hooks.ts`), plus `gameRedux.ts` which bridges mutable `game` state to React
- `src/Realm/` - realm/map definitions and registration (`Realms.ts`, `Realm.ts`, `Rewards.ts`, `tutorial_*`, `DevMap`)
- `src/Editor/`, `src/World/`, `src/App/`, `src/Manual/`, `src/Sidebar/`, etc. - editor, rendering, and UI components
- `src/types/` - shared domain types (`actions.ts`, `entity.ts`, `map.ts`, `tile.ts`, `vec.ts`, `aabb.ts`, `rune.ts`)
- `issues/` - tracked codebase issues / backlog; many describe known pitfalls in specific systems

## Architecture invariants (do not break)

1. **Startup side effects** (`src/main.tsx`): importing `./Game/worker` starts the fixed-rate `setInterval` game tick (`fps` in `src/Game/worker.ts`); realm imports register realms; `esbuildInit()` initializes `esbuild-wasm` with `/esbuild.wasm`; `SetupGlobals()` installs globals. Do not remove or reorder these imports casually.
2. **Tick order** (`src/Game/worker.ts`, per tick, using `rate = 1 / fps`):
   1. `runGameSelectors()` - notify React subscribers of mutable `game` state
   2. return if `game.framesLeft === 0`, then decrement; return if `game.realmId == ""`
   3. call `tick()` on each `game.workers[i]` and store the result in `lastAction`
   4. call the action `maker(a)` for each non-null action: `null` deletes `game.actions`, `true` leaves progress unchanged, an `ActionProgress` object is stored/updated
   5. call `processor(rate, entity, progress)` for each entity with an action: `true` deletes that action/progress, `false` keeps it
   6. if `!game.realmCompleted`, set it when `Realms.get(game.realmId).goals.every(g => g.check(game))`
   Handlers live in `src/Game/actionHandlers/*` as `[maker, processor]` tuples typed by `ActionHandler` in `src/types/actions.ts`.
3. **Two state domains by design**: `game` in `src/Game/game.ts` is an intentionally mutable singleton (`freshGame()`, `resetGame()`) mutated in place by runtime systems. Redux (`src/store/*`) holds UI/editor state. Do not "unify" simulation state into Redux or rewrite it with immutable patterns unless the task explicitly asks for that.
4. **Packed map data** (`src/types/map.ts`): tile planes are `Int32Array`s with `ValuesPerTile = 2`, `Offset.TILE_ID = 0`, `Offset.FOG_OF_WAR = 1`; index is `(y * plane.bounds[2] + x) * ValuesPerTile + offset`. `game.tileAt` / `setTileAt` slice/set 2-int tiles. Mind bounds checks and inclusive/exclusive AABB conventions.
5. **React bridge**: `useGameSelector(selector, eq?)` in `src/store/gameRedux.ts` subscribes to `game` and re-renders on change during `runGameSelectors()` each tick. Keep selectors cheap and pass stable equality functions (e.g. `arrayShallowEquals`).

## Script / runtime contract (high risk)

- `launchGolem` (`src/Game/launch_golem.ts`) awaits `esbuildIsInit`, transpiles the incantation with `esbuild-wasm` (TS loader) via `src/Game/esbuild.ts`, creates a blob URL, dynamic-imports it, requires a `tick` function, wraps the `rs` API with `proxyRS(entity)` (`src/Game/proxy.ts`), and pushes an `EntityTicker` into `game.workers`.
- User script entrypoint: `export const tick = (rs) => ...` returning an `Action` (usually via `rs.act.*`, e.g. `rs.act.IDLE()`).
- The `RS` API spans runtime and editor typings: `src/Game/RS.ts` (implementation), `src/Game/proxy.ts` (entity-binding proxy), `src/Editor/Editor/api.d.ts` (Monaco/editor declarations). Keep all three in sync when changing the API.
- Script contract reference: [docs/script-api.md](./docs/script-api.md) (must match the code above; update it with any script-facing change).
- Worker removal, `objectURL` revocation, and realm transitions are lifecycle-sensitive; audit cleanup paths when touching spawn/load/complete code.

## Change guidelines

- Prefer targeted fixes over broad refactors. Preserve the public script API and action semantics unless the task explicitly changes them.
- **If you change the tick pipeline, action `maker`/`processor` contract, `game` state model, map packing, `RS` API, or npm scripts, update this file in the same change.** There is no automated doc-drift check today (CI only runs a manual deploy of `npm run build`, and ESLint ignores Markdown), so keeping this guide accurate depends on the editor and reviewer.
- When adding an action/entity/tile, update all affected paths: type unions in `src/types/`, the handler in `src/Game/actionHandlers/*` and its dispatch in `src/Game/worker.ts`, `src/Game/RS.ts`, `src/Editor/Editor/api.d.ts`, validation, rendering, and tests.
- Check `issues/` for a writeup of the system you are changing before making behavioral edits.

## Validation checklist

- `npm run lint` for code changes
- `npm run test:ci` for logic or gameplay changes (add/update `*.spec.ts(x)` tests where practical)
- `npm run build` for type, build-config, or public API changes

## Known pitfalls (details in `issues/`)

- [01 - Golem spawn lifecycle leaks](issues/01-golem-spawn-lifecycle-leaks/README.md)
- [02 - Unhandled tick/script errors](issues/02-game-tick-unhandled-script-errors/README.md)
- [03 - Worker / blob URL cleanup leaks](issues/03-realm-load-worker-cleanup-leaks/README.md)
- [04 - Pathfinding bounds and heap correctness](issues/04-pathfinding-bounds-and-heap-correctness/README.md)
- [05 - State leaks across realm transitions](issues/05-state-leaks-across-realm-transitions/README.md)
- [06 - Validation and action handler bugs](issues/06-validation-and-action-handler-bugs/README.md)
- [07 - Unsafe localStorage parsing and Monaco model guards](issues/07-unsafe-localstorage-parsing-and-monaco-model-guards/README.md)
- [08 - `useGameSelector` subscription fragility](issues/08-game-selector-subscription-fragility/README.md)
- [09 - Repo tooling and sanity gaps](issues/09-repo-tooling-and-sanity-gaps/README.md)

Deeper documentation work (architecture, script API contract, contributor/LLM onboarding) is tracked in the remaining `issues/` writeups.
