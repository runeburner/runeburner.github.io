# State Leaks Across Realm Transitions (UI / Timing / Transient Runtime Data)

## Summary
Realm loading and completion reset only part of the game state. Some transient runtime values (notably `framesLeft`, UI camera/events/inspected tile, and other per-session state) are not fully reset, which can cause behavior and UI from one realm/session to leak into the next.

## Impact
- **Confusing UX:** camera/inspection/events may carry over unexpectedly between realms.
- **Timing bugs:** paused/speed-limited states can persist when a new realm starts.
- **Stale visuals:** old special effects/events may render after realm changes.
- **Harder debugging:** state is not normalized at realm boundaries, making bugs non-deterministic.

## Affected Areas
- `src/Game/game.ts` (`freshGame`, `loadMap`, `completeRealm`, `resetGame`)
- `src/Game/worker.ts` (`framesLeft` gating and decrement)
- `src/World/*` camera/inspection rendering (consumers of `game.ui`)

## Evidence (Current Behavior)

### 1) `framesLeft` is global and not normalized on load/complete
- `freshGame()` sets `framesLeft: Infinity`.
- `worker.ts` decrements `framesLeft` every tick and skips work when it reaches 0.
- `loadMap()` does not reset `framesLeft`.
- `completeRealm()` does not reset `framesLeft`.

Result: a paused/limited frame state can leak into another realm/session.

### 2) `loadMap()` does not reset UI state
`loadMap()` resets map/entities/actions/resources/powers but leaves `game.ui` unchanged:
- `ui.inspectedTile`
- `ui.camera`
- `ui.events`

This can leave stale camera/inspection/effect data in place after switching maps.

### 3) `completeRealm()` resets some state but not all runtime/UI state
`completeRealm()` clears entities/actions/workers and some counters, but does not:
- reset `framesLeft`
- clear `ui.events` / inspection / camera
- reset other transient values if added later

This creates inconsistent "clean slate" semantics compared to `freshGame()`.

### 4) Camera initialization is indirect
`determineInitialCameraPosition()` exists, but map loading does not explicitly apply it to `game.ui.camera`. Camera behavior may depend on previous state and render-time logic, which increases coupling.

## Reproduction Scenarios (Manual)
1. **Pause leak**
   - Enter a realm, set frames/time controls so `framesLeft` becomes limited/zero.
   - Load another realm.
   - Observe game still paused or frame-limited.

2. **UI stale state**
   - Inspect a tile / trigger special effects in one realm.
   - Switch realms.
   - Observe old inspection/camera/events persisting.

## Suggested Fix

### A. Define a single "realm session reset" routine
Create a helper (e.g. `resetRealmRuntimeState()` or `beginRealmSession(realm)`) used by both `loadMap()` and `completeRealm()` where appropriate.

Decide and document which state is:
- **persistent across realms** (e.g. completed realms, unlocked melodies, leaf totals)
- **per-realm** (entities, workers, actions, framesLeft, UI events/camera/inspection)

### B. Normalize per-realm transient fields on load
On `loadMap()` (or shared reset helper), explicitly reset:
- `framesLeft` (to default for active play)
- `ui.events = []`
- `ui.inspectedTile` (default or map-dependent)
- `ui.camera` (via `determineInitialCameraPosition(...)` if appropriate)

### C. Normalize on completion/reset paths too
Ensure `completeRealm()` and `resetGame()` follow consistent rules. If `resetGame()` is the "full reset", keep it as source of truth and reuse its pieces.

### D. Add regression tests
- Loading a realm resets pause/frame counter.
- Loading/completing a realm clears UI events.
- Camera/inspection defaults are deterministic after load.

## Notes / Related Issues
- Related to worker cleanup on realm transitions (`03-realm-load-worker-cleanup-leaks`).
- A small "game state lifecycle" comment/doc would prevent regressions (see `10-codebase-documentation-and-maintainability`).
