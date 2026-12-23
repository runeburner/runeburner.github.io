# Architecture

Factual description of how Runeburner currently works (source of truth: code). This complements [`AGENTS.md`](./AGENTS.md), which is the short operational guide. When code and this doc diverge, update this doc in the same change.

## 1. High-level overview

Runeburner is a frontend-only browser game (Vite + React + TypeScript). There is no backend.

Core loop: edit an incantation (TypeScript user script) in the editor -> "animate" a golem -> a fixed-rate game tick runs golem scripts and resolves actions against mutable simulation state -> when every goal of the active realm passes, the realm is marked complete -> React UI observes simulation state via `useGameSelector`. The player's objective is to script golems so their actions satisfy the active realm's goals.

### Two state domains (intentional)

| Domain | Where | Model | Used for |
|---|---|---|---|
| UI/editor state | `src/store/*` (Redux Toolkit store) | Immutable Redux slices (`sidebar`, `incantations`, `monacoModels`, `inspection`, `manual`) | Editor/models, sidebar page, manual, inspection, UI controls |
| Simulation state | `src/Game/game.ts` (`export const game = freshGame()`) | Mutable singleton object, mutated in place by runtime systems | Realm/session state, entities, action progress, map plane, resources/powers, workers, camera/events |

Do not unify these domains unless the task explicitly calls for an architecture change. Runtime systems read/write `game` directly; React components read it through `useGameSelector`.

## 2. Startup / bootstrap flow

Actual startup sequence in `src/main.tsx` (order matters because of side effects):

```text
src/main.tsx
  |- import ./Game/worker          (side effect: starts setInterval game tick immediately)
  |- import realm modules          (side effect: register realms in Realms map)
  |    ./Realm/tutorial_0..3
  |    ./Realm/DevMap
  |- createRoot(...).render(
  |    <Provider store={store}>    (Redux UI state)
  |      <I18NPicker />
  |      <App />
  |    </Provider>
  |  )
  |- esbuildInit()                 (async: initializes esbuild-wasm from /esbuild.wasm)
  `- SetupGlobals()                (installs window.Tile, window.EntityType, window.Memory)
```

Notes (current behavior):
- The game loop starts on `./Game/worker` import, before `esbuildInit()` resolves. Script launching awaits `esbuildIsInit` before transpiling.
- `esbuildInit()` (`src/Game/esbuild.ts`) calls `esbuild.initialize({ wasmURL: "/esbuild.wasm" })` and resolves the shared `esbuildIsInit` promise.
- `SetupGlobals()` (`src/Game/setupEnums.ts`) exposes `Tile`, `EntityType`, and an empty `Memory` object on `window` for script/runtime use.

## 3. Tick loop and frame pipeline

Defined in `src/Game/worker.ts`.

- Fixed cadence: configured by `fps` in `src/Game/worker.ts` (`rate = 1 / fps`, tick scheduled on that interval). Keep it stable; action processors advance by `rate`.
- Handler table maps `ActionType` -> `[maker, processor]` (`satisfies` typed contract).

Per-tick order:

```text
gameTick()
  1. runGameSelectors()                 // notify React subscribers (gameRedux)
  2. if (game.framesLeft === 0) return // paused/stopped
     game.framesLeft--
  3. if (game.realmId == "") return     // no active realm
  4. Worker/script phase:
       for each worker: worker.lastAction = worker.tick()
  5. Maker phase (action -> ActionProgress):
       for each worker.lastAction:
         p = handler[action.__type][0](action)
         p === null  -> game.actions.delete(action.id)
         p === true  -> keep existing progress unchanged
         else        -> game.actions.set(action.id, p)
  6. Processor phase (progress -> world mutation):
       for each entity with action progress:
         del = handler[progress.__type][1](rate, entity, progress)
         del === true  -> game.actions.delete(entity.id)
         del === false -> keep
  7. Completion check:
       if not completed and realm.goals.every(g => g.check(game)):
         game.realmCompleted = true
```

Important current behavior:
- Workers are ticked before action makers/processors; makers/processors read `game.workers[i].lastAction`.
- There is no generic try/catch around worker ticks or the tick pipeline (see constraints/issues).
- `game.realmCompleted` is set by the tick loop; applying rewards / realm transition is triggered by UI (`World/Goal/Goal.tsx` calls `game.completeRealm(...)`).

## 4. Action system contract

Types: `src/types/actions.ts`. Handlers: `src/Game/actionHandlers/*`.

### Action types

`ActionType` values: `IDLE`, `MOVE_NEXT_TO`, `MINE`, `SING`, `FADE`, `SMASH`.

Action shapes (`Action<T, V> = { __type: T; id: number } & V`):
- `MOVE_NEXT_TO`: `{ v: Vec }`
- `MINE`: `{ target: number }`
- `SMASH`: `{ target: number }`
- `SING` / `FADE` / `IDLE`: no extra fields

Progress shapes (`ActionProgress`) include positional progress (`pos`, `progress: Vec`) and optional target/path fields:
- `MOVE_NEXT_TOProgress`: `{ goal, path, pos, progress }`
- `MINEProgress` / `SMASHProgress`: targetted progress (`target`)
- `SINGProgress`: `{ heart, pos, progress }`
- `FADEProgress`: positional/base progress

### Handler contract

Each handler exports `[maker, processor] as const`.

```ts
maker(action) -> ActionProgress | true | null
  null   = discard action (delete action/progress entry for this id)
  true   = no-op / keep existing progress object
  object = set/update ActionProgress for this id

processor(rate, entity, progress) -> boolean
  true   = action complete/remove progress
  false  = continue next tick
```

### Current handler behavior (summary)

- `idle` (`idle.ts`): maker always `null`; processor returns `true`.
- `move_next_to` (`move_next_to.ts`): validates args/entity; ignores if already adjacent; computes/carries A* path (`aStarPath`); uses rune weight for movement cost/progress; moves along path while accumulating progress; may recompute path if blocked; completes when path length is 1.
- `mine` (`mine.ts`): validates target/entity/range/capacity; mineable entities are `ROCK` and `RUNE_CRYSTAL`; carries progress when continuing same target; adds rune crystals for rune-crystal targets and emits `addSpecialEffect`; removes depleted target entities.
- `smash` (`smash.ts`): validates adjacent `DUMMY` target; applies damage scaled by labor rune/powers; emits special effect.
- `sing` (`sing.ts`): requires golem with rune crystals and nearby heart; converts crystals to musical notes (`addMusicalNotes`) over progress; emits special effect.
- `fade` (`fade.ts`): returns fade progress; processor restores a life, decrements golem resource count, removes entity.

Action handlers mutate `game` directly (entities, map/FoW, resources, actions side effects) and may use `GLOBAL_SPEED_UP` (`src/debug.ts`).

## 5. Simulation state model (`src/Game/game.ts`)

`Game` is a plain mutable object created by `freshGame()` and exported as `game`. `resetGame()` currently does `Object.assign(game, freshGame())`.

### Key fields

- Realm/session: `realmId`, `realmCompleted`, `livesLeft`, `completedRealms`, `framesLeft`
- Runtime registries: `workers: EntityTicker[]`, `entities: Map<number, Entity>`, `actions: Map<number, ActionProgress>`
- Map: `plane: Plane` (`bounds` + packed `data` Int32Array)
- Economy/progression: `resources` (musicalNotes, leafs, golems, maxGolems), `powers` (leafPower, musicalStrength, movePerRune, capacityPerRune, workPerRune), `eldritchRunesUnlocked`, `melodies`, `choords`
- UI-adjacent runtime info: `ui.inspectedTile`, `ui.camera`, `ui.events` (special effects)

### Important methods / invariants

- `tileAt(v)` / `setTileAt(v, t)`: read/write one packed tile (`ValuesPerTile` ints) from `plane.data` using plane width (`bounds[2]`).
- `updateFoW(before, after, radius)`: decrements fog count for tiles in bounded radius around `before` and increments around `after` (used for entity movement/spawn/removal). Bounds are clamped via `BoundedAABB`.
- `canSeeTile(v)`: tile is visible when its fog counter is not `0`.
- Entity/tile queries: `entityAt`, `findClosestTile` (visible, matching tile, no entity on tile), `findAllTiles`, `findClosestEntity`, `findAllEntities`.
- `golemSpawnCoordinates()`: finds nearest `Tile.EMPTY` within radius 3 of `HEART`.
- `addMusicalNotes(n)`: mutates resources and recomputes `musicalStrength`.
- `animate(runes, incantation, eldritchRune)`: validates lives remain, decrements lives/increments golem count, allocates ID, computes spawn, creates golem entity, then calls `launchGolem(...)`. On resolution it updates FoW; it only adds entity to `game.entities` when launch succeeds (current behavior).
- `loadMap(realm, map)`: resets realm/session runtime state (keeps `leafs` and completed realms/melodies as stored on game), clears entities/actions, sets plane, inserts starting entities, and applies initial FoW for entities with `visionRange`.
- `damage(entity, damage)`: applies damage in order health -> armor -> shield; removes entity if all depleted.
- `removeEntity(id)`: removes entity from map state, adjusts golem count/FoW, deletes its action, deletes actions targeting it, removes worker entry by id.
- `completeRealm(realm)`: clears runtime state for active realm, clears workers/entities/actions, applies rewards once per realm, recalculates leaf power, calls `runGameSelectors()`.
- `addSpecialEffect`, `unlockMelody`, `fadeWorker` mutate runtime state used by UI/gameplay.

## 6. Map data representation

Types: `src/types/map.ts`. Parsing/loading: `src/Realm/Realms.ts`.

- Tile plane is packed:
  - `ValuesPerTile = 2`
  - `Offset.TILE_ID = 0`
  - `Offset.FOG_OF_WAR = 1`
- Index formula: `(y * width + x) * ValuesPerTile + offset`, where `width = plane.bounds[2]`.
- `Plane`:
  - `bounds: AABB` (Int32Array)
  - `data: Int32Array` (packed tile values)

Realm map loading:
- `registerRealm(realm)` stores realm in `Realms` map (`src/Realm/Realms.ts`).
- `loadRealm(realm)` resets global ID counter (`ID.reset()`), parses `realm.mapData`, then calls `game.loadMap(...)`.
- `parseMap()` splits rows by `\n`, cells by `,`, values by `/` (ints), builds a packed plane and writes tile IDs (FoW defaults to 0, later initialized by `loadMap`/`updateFoW`).

Coordinates use `Vec = [x, y]` (`src/types/vec.ts`); `dist` is Chebyshev-like (max axis delta), which matches adjacency/range checks used by gameplay.

## 7. Script compilation / execution architecture

This is a high-risk contract surface.

### End-to-end flow

```text
Incantation source (editor/Redux state)
  -> launchGolem(entity, incantation)                  (src/Game/launch_golem.ts)
  -> await esbuildIsInit
  -> transpile TS -> JS                                (src/Game/esbuild.ts)
  -> Blob URL + dynamic import(/* @vite-ignore */ o)
  -> require exported `tick` function
  -> proxy = proxyRS(entity)                           (src/Game/proxy.ts -> src/Game/RS.ts)
  -> push EntityTicker into game.workers
       tick() => userTick(proxy) returns Action
  -> worker tick stores lastAction
  -> action maker/processor handlers mutate game
```

### Contract locations (keep in sync)

- Script API reference (doc): `docs/script-api.md`
- Runtime API implementation: `src/Game/RS.ts`
- Entity-binding proxy: `src/Game/proxy.ts` (`InternalAPI` binds entity as first arg; caches proxied members)
- Editor-visible typings: `src/Editor/Editor/api.d.ts`
- Argument validation: `src/Game/validation.ts`
- Action shapes/semantics: `src/types/actions.ts`, `src/Game/actionHandlers/*`

### Current runtime behavior / constraints

- Script module must export `tick`. If missing/non-function, `launchGolem` revokes the blob URL and returns `false`.
- On successful launch, a worker is pushed with `{ id, tick, objectURL, lastAction }` and `lastAction` initialized to `IDLE`.
- `worker.ts` calls `worker.tick()` every frame (while game is active) with no protective error boundary.
- Transpile/import/runtime failures may reject `launchGolem`; caller/lifecycle handling is limited (known issue area).
- `animate()` currently adjusts lives/golem count before the async launch completes and only inserts the entity on success (known issue area).

## 8. Realm loading and progression flow

Realm definitions live under `src/Realm/*` (`Realm.ts`, `Realms.ts`, tutorials/DevMap, etc.).

- Registration: realm modules are imported by `src/main.tsx` and register themselves (via `registerRealm`).
- Loading: UI starts a realm (e.g. `src/Yggdrasil/RealmNode.tsx`) by calling `loadRealm(realm)`.
- `loadRealm()` resets IDs, parses the map string to a `Plane`, and calls `game.loadMap(realm, map)`.
- During play, `worker.ts` checks goals and sets `game.realmCompleted`.
- Completion UI (`src/World/Goal/Goal.tsx`) displays goals/rewards; when user confirms completion it calls `game.completeRealm(realm)` and navigates to the Yggdrasil page.
- `completeRealm()` applies rewards only once per realm (`completedRealms` guard), clears active runtime state, recalculates leaf power, and triggers selector updates.

## 9. UI / rendering data flow

- React app shell: `src/App/App.tsx` renders `ResourceHeader`, `Sidebar`, and page wrappers selected by Redux `sidebar` state.
- Redux UI state is read/written with typed hooks (`src/store/hooks.ts`, `src/store/store.ts`).
- Simulation state is observed with `useGameSelector(selector, eq?)` (`src/store/gameRedux.ts`):
  - Components subscribe a check function.
  - `runGameSelectors()` iterates subscriptions and executes them.
  - The hook stores the selected value in a ref and forces rerender when `eq` says it changed (default `===`; `arrayShallowEquals` helper exists).
- `runGameSelectors()` is called every game tick (`worker.ts`) and also after `completeRealm()`.

Current behavior note: selector subscriptions use a module-level mutable array and manual swap-remove unsubscribe; selectors should be cheap and use stable equality where needed.

## 10. Known architectural constraints / tech debt

These are current constraints/known issues (not desired behavior):

- [01 - Golem spawn lifecycle leaks](./issues/01-golem-spawn-lifecycle-leaks/README.md)
- [02 - Unhandled tick/script errors](./issues/02-game-tick-unhandled-script-errors/README.md)
- [03 - Worker / blob URL cleanup leaks](./issues/03-realm-load-worker-cleanup-leaks/README.md)
- [04 - Pathfinding bounds and heap correctness](./issues/04-pathfinding-bounds-and-heap-correctness/README.md)
- [05 - State leaks across realm transitions](./issues/05-state-leaks-across-realm-transitions/README.md)
- [06 - Validation and action handler bugs](./issues/06-validation-and-action-handler-bugs/README.md)
- [07 - Unsafe localStorage parsing and Monaco model guards](./issues/07-unsafe-localstorage-parsing-and-monaco-model-guards/README.md)
- [08 - `useGameSelector` subscription fragility](./issues/08-game-selector-subscription-fragility/README.md)
- [09 - Repo tooling and sanity gaps](./issues/09-repo-tooling-and-sanity-gaps/README.md)
- [10 - Codebase documentation and maintainability](./issues/10-codebase-documentation-and-maintainability/README.md)

Related docs: [11 - AGENTS guide](./issues/11-llm-agent-guide-missing-agents-md/README.md), [13 - script runtime/API contract doc](./issues/13-script-runtime-api-contract-doc-missing/README.md) (addressed by [`docs/script-api.md`](./docs/script-api.md)), [14 - contributor/LLM onboarding docs](./issues/14-contributor-and-llm-onboarding-docs-missing/README.md).
