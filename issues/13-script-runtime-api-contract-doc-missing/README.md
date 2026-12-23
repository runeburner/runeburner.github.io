# Missing Script Runtime / `RS` API Contract Documentation

## Summary
Runeburner exposes a programmable script runtime (user "incantations") but there is no dedicated documentation for the script contract. The behavior is defined across types, runtime code, and editor typings, which makes it easy for both users and LLMs to generate invalid scripts or make breaking runtime changes.

## Impact
- **Broken user scripts:** unclear `tick` signature/return expectations lead to invalid incantations.
- **API drift:** `RS` behavior can diverge between runtime (`src/Game/RS.ts`), proxy/validation, and editor typings (`src/Editor/Editor/api.d.ts`).
- **Harder debugging:** compile/runtime failures and action validation behavior are not documented.
- **Risky refactors:** agents may change action shapes or method names without realizing they are part of the script-facing contract.

## Affected Areas
- `src/Editor/Editor/api.d.ts` (editor-visible script API types)
- `src/Game/launch_golem.ts` (script load/execute lifecycle)
- `src/Game/RS.ts` (actual API implementation)
- `src/Game/proxy.ts` (proxy/wrapping behavior)
- `src/Game/validation.ts` (argument validation)
- `src/types/actions.ts` and `src/Game/actionHandlers/*` (action semantics)
- Missing docs (`docs/script-api.md` or equivalent)

## Evidence (Current Behavior)

### 1) Script entrypoint contract is implicit
`launchGolem()` loads a transpiled module and expects:
- a `tick` export
- `tick` to be callable
- `tick(proxy)` to return an action each worker tick

If `tick` is missing, the worker is rejected. Other failures (transpile/import/runtime errors) are not well documented and can be mishandled (see related issues).

### 2) Script API is split across multiple files
The script-facing contract is defined in several places:
- **Editor type declarations:** `src/Editor/Editor/api.d.ts` (what users see in autocomplete/types)
- **Runtime implementation:** `src/Game/RS.ts` (actual behavior)
- **Runtime bridge/proxy:** `src/Game/proxy.ts`
- **Validation helpers:** `src/Game/validation.ts`

There is no single doc that states "this is the supported API" and what is guaranteed.

### 3) Action semantics are only discoverable from code
The available actions and their meaning are encoded in:
- `src/types/actions.ts` (action shapes)
- `src/Game/actionHandlers/*` (actual gameplay effects/preconditions)
- `src/Game/RS.ts` (constructors for actions returned by `rs.act.*`)

Examples of undocumented behavior:
- `MOVE_NEXT_TO` expects a vec and pathing/movement rules apply
- `MINE`/`SMASH` target entity IDs
- `SING` converts rune crystals to musical notes under specific conditions
- `FADE` removes golem and restores a life (game logic)
- Invalid args may return empty results / no-op-ish behavior depending on method

### 4) Error behavior and limitations are undocumented
There is no user/developer doc explaining:
- what happens on syntax/type errors during transpilation
- what happens when `tick` throws at runtime
- what happens when an invalid action is returned
- how often `tick` runs (once per game tick / frame)
- performance expectations (keep tick fast, avoid heavy loops)

## Suggested Fix
Add a dedicated script runtime contract doc (recommended: `docs/script-api.md`) and link it from `README.md` and `AGENTS.md`.

### Recommended doc contents (concrete)

#### 1) Quick start (working example)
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

#### 2) Entrypoint contract
- Required export: `tick`
- Supported signature: `(rs: RS) => Action`
- Called once per worker/game tick (fixed-rate game loop; script runs when the worker is ticked)
- Must return a valid action object (normally via `rs.act.*`)

#### 3) `RS` API reference (current supported surface)
Document each namespace/method with args, return type, and behavior caveats:
- `rs.world.findAll(entityType, radius)`
- `rs.world.findClosestEntity(entityType)`
- `rs.me.runeCrystals()`
- `rs.me.runeCrystalCapacity()`
- `rs.me.isInRange(v)`
- `rs.me.hasPathTo(v)`
- `rs.act.MOVE_NEXT_TO(v)`
- `rs.act.MINE(id)`
- `rs.act.SING()`
- `rs.act.FADE()`
- `rs.act.SMASH(id)`
- `rs.act.IDLE()`

Also document:
- coordinate format (`Vec = [x, y]`)
- entity object fields that scripts rely on (`id`, `pos`, `__type`, etc.)
- common entity type strings/constants used in examples

#### 4) Action semantics (user-facing)
For each action, document:
- purpose
- required preconditions (target exists, in range, path exists, etc.)
- what happens when preconditions fail (action dropped / no effect / retry behavior)
- notable side effects (resource gain, golem fade, damage)

#### 5) Validation and failure behavior (current vs desired)
Be explicit about current behavior:
- invalid args may be rejected by runtime validators
- missing `tick` export prevents worker creation
- transpile/import/runtime exceptions may surface as failures (link `issues/01`, `issues/02`)

If behavior is unstable/buggy, label it clearly so docs don't over-promise.

#### 6) Versioning / compatibility rules for maintainers
Add a "when changing script API" checklist:
- update `src/Game/RS.ts`
- update `src/Editor/Editor/api.d.ts`
- update validators/proxy as needed
- update docs/examples
- add/adjust tests (validation + action handler behavior)

## Suggested Priority
P1. This is a core product surface (the game is about scripting golems), so undocumented API behavior creates avoidable bugs and confusion.

## Notes
- This doc should be written for both players (how to script) and maintainers (what is contractually supported).
- Keep examples aligned with actual runtime behavior, not aspirational API design.
