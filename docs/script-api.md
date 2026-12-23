# Script runtime / `RS` API contract

This document describes the **current** script-facing contract for Runeburner incantations. It is for both players writing scripts and maintainers changing the runtime.

**Source of truth (keep in sync):**
- Runtime implementation: [`src/Game/RS.ts`](../src/Game/RS.ts)
- Entity-binding proxy: [`src/Game/proxy.ts`](../src/Game/proxy.ts)
- Editor-visible typings: [`src/Editor/Editor/api.d.ts`](../src/Editor/Editor/api.d.ts)
- Validation helpers: [`src/Game/validation.ts`](../src/Game/validation.ts)
- Action shapes/dispatch: [`src/types/actions.ts`](../src/types/actions.ts), [`src/Game/worker.ts`](../src/Game/worker.ts)
- Action semantics: [`src/Game/actionHandlers/`](../src/Game/actionHandlers/)

When code and this doc diverge, update this doc in the same change. Where behavior is buggy/unstable today, this doc labels it as **current behavior** and links the tracking issue.

## Quick start

```ts
export const tick = (rs: RS) => {
  const crystal = rs.world.findClosestEntity("RUNE_CRYSTAL");
  if (!crystal) return rs.act.IDLE();

  if (rs.me.isInRange(crystal.pos)) {
    return rs.act.MINE(crystal.id);
  }
  return rs.act.MOVE_NEXT_TO(crystal.pos);
};
```

## Entrypoint contract

- **Required export:** `tick`.
- **Signature:** `(rs: RS) => Action` (the editor typings declare `type Ticker = (rs: RS) => Action`).
- **When it runs:** once per worker per game tick. The game loop runs at a fixed rate (`fps = 30`, so ~33ms per tick) in [`src/Game/worker.ts`](../src/Game/worker.ts). Each tick, every worker's `tick(rs)` is called to produce a `lastAction`, then action makers/processors run.
- **Return value:** return a valid action object, normally created by `rs.act.*`. The action is tagged with the acting entity's `id` by the `rs.act.*` constructor.

## Runtime lifecycle (current behavior)

Script launch flow (`src/Game/launch_golem.ts`):
1. `animate()` (`src/Game/game.ts`) checks lives, allocates a golem entity/id/spawn position, then calls `launchGolem(entity, incantation)`.
2. `launchGolem` awaits `esbuildIsInit`, transpiles the incantation with `esbuild-wasm` (TypeScript loader), creates a blob module, and dynamic-imports it.
3. The imported module must export `tick` as a function. If missing/non-function, the blob URL is revoked and launch returns `false` (no worker is added).
4. On success, a worker is pushed into `game.workers` with `{ id, tick: () => tick(proxy), objectURL, lastAction: IDLE }`.
5. `animate()` adds the entity to `game.entities` only when launch resolves to `true`.

Current caveats:
- `animate()` decrements `livesLeft` / increments golem count before the async launch result; if launch fails, state can leak (see [issue 01](../issues/01-golem-spawn-lifecycle-leaks/README.md)).
- Transpile/import/runtime errors during launch can reject the promise; `animate()` does not catch them (issue 01).
- Worker `objectURL`s/workers are not fully cleaned up across all lifecycle paths (see [issue 03](../issues/03-realm-load-worker-cleanup-leaks/README.md)).
- Worker `tick()` execution and action maker/processor execution are **not** wrapped in runtime guards; a thrown error can break the tick frame (see [issue 02](../issues/02-game-tick-unhandled-script-errors/README.md)).
- Invalid action objects returned by scripts are not fully validated before dispatch; behavior depends on the handler/path (see [issue 02](../issues/02-game-tick-unhandled-script-errors/README.md), [issue 06](../issues/06-validation-and-action-handler-bugs/README.md)).

## Data model

### Coordinates

```ts
type Vec = [number, number]; // [x, y]
```

- `dist(a, b)` is Chebyshev distance: `max(|dx|, |dy|)`. This means diagonal adjacency counts as distance `1`.
- `rs.me.isInRange(v)` is `dist(me.pos, v) <= 1`.

### Entity types

```ts
EntityType.HEART         // "HEART"
EntityType.GOLEM         // "GOLEM"
EntityType.DUMMY         // "DUMMY"
EntityType.ROCK          // "ROCK"
EntityType.RUNE_CRYSTAL  // "RUNE_CRYSTAL"
```

### Common entity fields

All entities expose:

```ts
{ id: number; pos: Vec; __type: EntityType; /* type-specific fields */ }
```

Type-specific fields (current typings): 
- `HEART`: `health`, `armor`, `shield`, `visionRange`
- `GOLEM`: `health`, `armor`, `shield`, `runeCrystals`, `runes`, `mana`, `eldritchRune?`, `visionRange`
- `DUMMY`: `health`, `armor`, `shield`
- `ROCK` / `RUNE_CRYSTAL`: `quantity`, `hardness`

`rs.world.*` query results are `structuredClone`d values (not live mutable game objects).

### Globals

The runtime/editor exposes globals for scripts:

```ts
window.Tile        // { EMPTY: 0 }
window.EntityType  // EntityType map
window.Memory      // shared mutable object (any), for script-to-script communication
```

`Memory` is shared across incantations; use it intentionally and defensively.

## `RS` API reference

The `RS` object passed to `tick` is a proxy bound to the current golem/entity (`src/Game/proxy.ts`). Methods are read as `rs.<namespace>.<method>(...)`.

### `rs.world`

| Method | Returns | Current behavior / caveats |
|---|---|---|
| `findAll(entityType, radius)` | `Entity[]` | Validates args as `(string, number)`; returns `[]` on invalid args. Returns cloned entities whose `__type` matches and whose position is within a radius AABB (`RadiusAABB`). **Current behavior:** does not apply a fog-of-war visibility filter. |
| `findClosestEntity(entityType)` | `Entity \| null` | Validates arg as `(string)`; returns `null` on invalid args. Returns the cloned nearest visible (`canSeeTile`) entity of that type, or `null`. Distance uses Chebyshev `dist`. |

### `rs.me`

| Method | Returns | Current behavior / caveats |
|---|---|---|
| `runeCrystals()` | `number` | Current golem rune-crystal count. Returns `-1` if the bound entity is not a golem. |
| `runeCrystalCapacity()` | `number` | `runes[VOID] * game.powers.capacityPerRune` for golems. Returns `-1` if not a golem. |
| `isInRange(v)` | `boolean` | Validates `v` as a `Vec`; returns `false` on invalid args. Returns `dist(me.pos, v) <= 1`. |
| `hasPathTo(v)` | `boolean` | Returns `aStarPath(me.pos, v) !== null`. **Current behavior:** no runtime arg validation; pathfinding has known edge cases (see [issue 04](../issues/04-pathfinding-bounds-and-heap-correctness/README.md)). |

### `rs.act`

These methods construct action objects. They do not perform gameplay by themselves; the game loop validates/applies them via action handlers.

| Method | Action | Notes |
|---|---|---|
| `MOVE_NEXT_TO(v)` | `MOVE_NEXT_TO` | Move next to tile/position `v`. |
| `MINE(id)` | `MINE` | Mine/interact with a mineable entity by id (see action semantics). |
| `SING()` | `SING` | Convert carried rune crystals into musical notes at a heart. |
| `FADE()` | `FADE` | Remove this golem and restore one life. |
| `SMASH(id)` | `SMASH` | Attack/damage an entity by id. |
| `IDLE()` | `IDLE` | Do nothing this tick. |

## Action semantics (current)

The maker/processor handlers live in [`src/Game/actionHandlers/`](../src/Game/actionHandlers/). Maker return meanings: `null` = discard action, `true` = keep existing progress, object = set/update progress. Processor return meanings: `true` = complete/remove action, `false` = continue.

### `MOVE_NEXT_TO`

- **Args:** `v: Vec` (validated by maker).
- **Preconditions:** acting entity must be a golem; target must not already be adjacent (`dist <= 1`).
- **Behavior:** computes an A* path (`aStarPath`) toward `v`. If a path exists, stores a movement progress action and moves along the path over time.
- **Speed/cost:** movement progress scales with WIND rune/powers and is slowed by carried rune weight. Speed also scales with current musical/leaf/blood-rune multipliers (current implementation detail).
- **Blocking/path changes:** if blocked by an entity, attempts to repath; if no path exists, action is dropped/completes.
- **Completion:** when the path reaches the adjacent target position. Fog of war is updated as the golem moves.

### `MINE`

- **Args:** `target: number` (entity id; validated by maker).
- **Preconditions:** acting entity is a golem; target exists and is mineable (`ROCK` or `RUNE_CRYSTAL`); target is adjacent.
- **Rune crystal capacity:** if mining a `RUNE_CRYSTAL`, the golem must have free capacity (`runeCrystals < runes[VOID] * game.powers.capacityPerRune`); otherwise action is dropped.
- **Behavior:** accumulates mining progress (scaled by LABOR/powers and current multipliers). On completion cycles, decreases target `quantity`; for `RUNE_CRYSTAL` also increases golem `runeCrystals`. Emits a special effect.
- **Completion:** when target quantity reaches 0 (target removed) or, for rune crystals, when golem reaches capacity.

### `SING`

- **Args:** none.
- **Preconditions:** acting entity is a golem with `runeCrystals > 0`; a `HEART` entity exists and is adjacent.
- **Behavior:** accumulates progress (scaled by LABOR/powers and current multipliers). Each completed cycle consumes 1 rune crystal and calls `game.addMusicalNotes(1)`.
- **Completion:** when `golem.runeCrystals === 0`.

### `SMASH`

- **Args:** `target: number` (entity id; validated by maker).
- **Preconditions (maker):** valid numeric target id, acting entity is a golem, target exists, target is adjacent.
- **Behavior (processor):** damages a target that has `health` (current implementation checks `"health" in target`). Applies 1 damage per completed cycle, scaled by current power multipliers (and BLOOD rune bonus when actor is a golem with BLOOD).
- **Completion:** when target dies/is removed, or target becomes invalid.

### `FADE`

- **Args:** none.
- **Preconditions:** acting entity exists.
- **Behavior:** after a fixed fade progress, removes the entity and restores `+1` life.
- **Notes:** Use with care; this destroys the golem worker/entity.

### `IDLE`

- **Behavior:** no-op. Maker discards it; processor treats it as complete.

## Failure behavior and limitations (current)

- **Syntax/type/transpile errors:** launch fails during transpilation/import; see launch caveats above.
- **Missing `tick`:** worker is not created; `launchGolem` returns `false`.
- **`tick` throws at runtime:** currently unguarded and can destabilize the tick (issue 02).
- **Invalid action returned:** currently not fully validated; may be dropped or cause handler/dispatch errors (issues 02/06).
- **Performance:** `tick` runs on the game loop; keep it fast. Avoid heavy loops, large allocations, or long blocking work inside `tick`.
- **Determinism/state:** scripts can use `Memory` (shared mutable global) for coordination; this is powerful but easy to misuse.

## Maintainer checklist: changing the script API

When changing script-facing behavior, update all affected surfaces in the same change:

- [ ] `src/Game/RS.ts` (runtime API behavior)
- [ ] `src/Game/proxy.ts` (binding/proxy behavior)
- [ ] `src/Editor/Editor/api.d.ts` (editor typings/autocomplete contract)
- [ ] `src/Game/validation.ts` (argument validation)
- [ ] `src/types/actions.ts` and `src/Game/actionHandlers/*` (action shape/semantics)
- [ ] `docs/script-api.md` (this doc) and examples
- [ ] Tests for validation/action/dispatch behavior where practical
- [ ] `AGENTS.md` / `ARCHITECTURE.md` when contracts/invariants change
