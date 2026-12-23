# Realm Load / Worker Cleanup Leaks (Stale Workers + Blob URLs)

## Summary
Worker lifecycle cleanup is incomplete. When realms are loaded/reset, old worker tickers may remain active, and worker object URLs created from compiled scripts are never revoked. This can cause stale scripts to keep acting after a realm change and can leak memory over time.

## Impact
- **Stale behavior after realm changes:** old workers may continue ticking and mutating game state.
- **Memory leaks:** blob URLs created per golem script are never revoked.
- **Hard-to-debug ghost actions:** actions/entities from previous realms/scripts may interfere with the current session.
- **Inconsistent reset semantics:** `loadMap()`, `completeRealm()`, and `removeEntity()` each clean up different subsets of state.

## Affected Areas
- `src/Game/game.ts` (`loadMap`, `completeRealm`, `removeEntity`, `animate`)
- `src/Game/launch_golem.ts` (`launchGolem` creates blob URLs and pushes workers)
- `src/Game/worker.ts` (ticks all workers every frame)

## Evidence (Current Behavior)

### 1) `loadMap()` does not clear workers
`loadMap()` resets many fields (entities, actions, plane, resources, powers) but does not clear `this.workers`.
- Existing worker tickers remain in `game.workers`.
- `worker.ts` continues iterating/ticking them every frame.

### 2) `completeRealm()` clears workers but does not revoke object URLs
`completeRealm()` sets `this.workers = []` but never calls `URL.revokeObjectURL(...)` on worker `objectURL`s.
- This drops references to workers but leaks blob URLs.

### 3) `removeEntity()` removes the worker record but does not revoke object URL
When an entity is removed, code splices the worker out of `game.workers` but does not revoke its blob URL.
- Applies to faded/removed golems.

### 4) `launchGolem()` only revokes on one failure path
`launchGolem()` revokes the object URL only when a module loads but has no valid `tick` export.
- It does not revoke on transpile/import exceptions.
- It does not provide a cleanup/dispose function for normal worker teardown.

### 5) No explicit "dispose worker" abstraction
Worker cleanup logic is spread across multiple code paths and is incomplete/inconsistent.

## Reproduction Scenarios (Manual)
1. Spawn one or more golems in a realm.
2. Load another realm (or reload current realm) via UI/debug flow.
3. Observe that old worker objects were not explicitly stopped/revoked (code-level leak). In some cases stale actions may continue if entity IDs/state collide or are reused unexpectedly.

Memory-oriented reproduction:
1. Repeatedly spawn/fade golems many times.
2. Inspect memory growth / number of blob URLs over time (browser devtools).

## Suggested Fix

### A. Introduce a single worker disposal helper
Create a helper (e.g. `disposeWorker(worker)` / `disposeAllWorkers()`) that:
- revokes `worker.objectURL` safely (`try/catch`)
- removes worker from arrays/maps as needed
- optionally marks worker as disposed

Use it everywhere workers are removed.

### B. Clear/dispose workers on realm transitions
- In `loadMap()`: dispose and clear all existing workers before loading new map entities.
- In `completeRealm()`: dispose workers before clearing.
- In any "reset game" path: dispose workers too.

### C. Dispose worker on entity removal
When `removeEntity()` removes a golem worker, revoke its object URL.

### D. Handle object URL lifecycle in `launchGolem()`
- Use `try/finally`/`catch` to ensure URL is revoked on failure.
- On success, transfer ownership clearly (worker owns URL until disposal).

### E. Consider worker ownership model
Options:
- Store workers by entity ID (`Map<number, EntityTicker>`) for O(1) removal and clearer ownership.
- Keep array only if iteration order matters and you still maintain a map/index.

### F. Add tests
- Loading a new realm removes old workers and revokes URLs (mock `URL.revokeObjectURL`).
- Removing a golem entity revokes its URL once.
- Failed `launchGolem()` transpile/import revokes URL.

## Notes / Related Issues
- Related to spawn lifecycle bugs (`01-golem-spawn-lifecycle-leaks`).
- Related to game tick resilience (`02-game-tick-unhandled-script-errors`).
