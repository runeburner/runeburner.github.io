# Golem Spawn Lifecycle Leaks (Resources / FoW / Unhandled Failures)

## Summary
`game.animate()` reserves golem resources and decrements lives before the spawn is guaranteed to succeed. If spawning fails (no valid spawn tile, transpile/import error, missing `tick` export), the game can leak `livesLeft`, `resources.golems`, and fog-of-war visibility. `launchGolem()` also lacks error handling for transpilation/import, which can produce unhandled promise rejections.

## Impact
- **Gameplay state corruption:** available lives and golem count can drift from reality.
- **Soft-lock risk:** players may lose spawn attempts permanently when a script fails to compile/load.
- **Fog-of-war leaks/incorrect visibility:** FoW can be incremented for a golem that never gets added to the world.
- **Noisy runtime failures:** uncaught promise rejections make debugging harder and can hide the real cause.

## Affected Areas
- `src/Game/game.ts` (`animate`, `removeEntity`, `updateFoW`)
- `src/Game/launch_golem.ts` (`launchGolem`)
- `src/Game/worker.ts` (tick loop assumes valid workers/actions)

## Evidence (Current Behavior)

### 1) Resources are reserved before validation/spawn success
In `animate()`:
- `this.livesLeft--` and `this.resources.golems++` happen immediately.
- Then it computes a spawn coordinate and returns early if none is found (no refund).
- Then it creates a golem object and calls `launchGolem(...)`.

This means failure after reservation leaves the counters mutated.

### 2) FoW is applied even on launch failure
`animate()` does:
```ts
launchGolem(golem, incantation).then((success) => {
  this.updateFoW(null, golem.pos, golem.visionRange);
  if (!success) return;
  this.entities.set(id, golem);
});
```
Problems:
- FoW is updated before confirming success.
- On failure (`success === false`), the entity is never added but FoW has already been applied.
- No refund of `livesLeft` / `resources.golems`.

### 3) `launchGolem()` does not catch transpile/import errors
`launchGolem()`:
- awaits `esbuildIsInit`
- calls `transpile(incantation)` with no `try/catch`
- dynamically imports the generated blob module with no `catch`
- only handles the "module loaded but no valid `tick` function" case

Compile errors, syntax/runtime errors during module evaluation, or import failures can reject the promise. Since `animate()` does not attach `.catch(...)`, this becomes an unhandled rejection and leaves reserved state behind.

### 4) Spawn and execution are coupled to mutable global state
The golem object is created before script validation and then passed into `launchGolem()`. If the script never loads, the partially-prepared spawn still caused side effects (counters/FoW).

## Reproduction Scenarios (Manual)
1. **No spawn space near heart**
   - Fill/block tiles around the heart so `golemSpawnCoordinates()` returns `null`.
   - Attempt to animate a golem repeatedly.
   - Observe `livesLeft` decreasing and/or golem count drifting (depending on UI/state usage).

2. **Invalid user script (compile error)**
   - Enter invalid TypeScript/JS in the editor and animate.
   - Observe transpile/import failure in console.
   - Observe reserved life/golem count not refunded.

3. **Module without `tick` export**
   - Script compiles but exports no `tick`.
   - `launchGolem()` returns `false`.
   - Observe FoW/counter side effects without an entity being spawned.

## Suggested Fix

### A. Make spawn transactional (reserve -> commit/rollback)
Refactor `animate()` to use a transactional flow:
- Validate preconditions first (realm active, lives available, spawn coord exists).
- Reserve resources only when spawn is about to begin.
- On any failure, rollback reservation (lives/golems) and avoid world mutations.
- Only apply FoW and add entity after successful script load/validation.

Example shape (conceptual):
```ts
const coord = this.golemSpawnCoordinates();
if (!coord || this.livesLeft <= 0) return;

this.livesLeft--;
this.resources.golems++;

const ok = await launchGolem(golem, incantation);
if (!ok) {
  this.livesLeft++;
  this.resources.golems--;
  return;
}

this.updateFoW(null, golem.pos, golem.visionRange);
this.entities.set(id, golem);
```

(Exact structure may vary; important part is rollback on all failures.)

### B. Make `launchGolem()` return `false` on all expected failures
Wrap transpile/import/tick validation in `try/catch` and return `false` (or a typed error result) instead of throwing.
- Revoke created object URLs on failure.
- Optionally log a user-visible error (UI toast / console with context).

### C. Avoid partial side effects before success
- Do not call `updateFoW` until the worker/entity is fully committed.
- Consider creating the worker record and entity in one "commit" step.

### D. Add tests for spawn failure cases
- No spawn coordinate available -> no net state change.
- Invalid script compile/import -> no net state change.
- Missing `tick` -> no net state change and blob URL revoked.

## Notes / Related Issues
- Related to worker cleanup/blob URL leaks (see `03-realm-load-worker-cleanup-leaks`).
- Related to unguarded game tick/script execution errors (see `02-game-tick-unhandled-script-errors`).
