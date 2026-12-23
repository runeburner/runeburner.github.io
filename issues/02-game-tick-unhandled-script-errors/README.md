# Game Tick Breakage from Unhandled Script/Action Errors

## Summary
The main game loop (`gameTick`) executes user-provided worker ticks and action handlers without runtime guards. Any exception thrown by a user script or by an action maker/processor can interrupt the tick and destabilize gameplay.

## Impact
- **Game loop stalls or becomes unreliable** after a bad script/action.
- **Hard-to-recover session state** (some entities/actions updated, others not).
- **Poor debugging UX** for players writing incantations (one bad tick can break everything).
- **Potential cascading errors** if partial state is left behind.

## Affected Areas
- `src/Game/worker.ts` (`gameTick`, `setInterval(gameTick, ...)`)
- `src/Game/launch_golem.ts` (user scripts become worker `tick()` functions)
- `src/Game/actionHandlers/*` (maker/processor logic)
- `src/Game/game.ts` (shared mutable state mutated during tick)

## Evidence (Current Behavior)

### 1) Worker ticks are unguarded
In `gameTick()`:
```ts
for (let i = 0; i < game.workers.length; i++) {
  const action = game.workers[i].tick();
  game.workers[i].lastAction = action;
}
```
If `tick()` throws (user script bug), the exception escapes the loop and the rest of the frame is skipped.

### 2) Action maker/processor execution is unguarded
The loop also does:
- `const f = handler[a.__type][0] ...; const p = f(a);`
- `const f = handler[p.__type][1] ...; const del = f(rate, e, p);`

No `try/catch` around these calls. A bad action shape or unexpected runtime condition can throw and abort the frame.

### 3) `setInterval` does not provide recovery
`setInterval(gameTick, 1000 / fps)` will keep scheduling ticks, but each tick may repeatedly fail once state is corrupted. There is no error boundary, backoff, or per-worker disable mechanism.

### 4) User scripts are first-class input
`launchGolem()` imports user-authored code and stores `tick()` directly. This makes runtime exceptions a normal risk, not an edge case.

## Reproduction Scenarios (Manual)
1. Create an incantation that throws (`throw new Error("boom")`) inside `tick()`.
2. Spawn a golem with that incantation.
3. Observe the game loop failing when the worker tick runs (and subsequent behavior becoming inconsistent).

Another case:
- Return malformed actions from `tick()` (wrong shape/type) that trigger assumptions in handlers.

## Suggested Fix

### A. Guard per-worker tick execution
Wrap each worker tick in `try/catch` so one bad script does not kill the whole frame.
- On error, mark worker as failed/idle for the frame.
- Optionally auto-fade or disable the offending worker after repeated failures.
- Surface a readable error message (once) to the player.

Example (conceptual):
```ts
try {
  game.workers[i].lastAction = game.workers[i].tick();
} catch (err) {
  console.error("Worker tick failed", { workerId: game.workers[i].id, err });
  game.workers[i].lastAction = { __type: ActionType.IDLE, id: game.workers[i].id };
}
```

### B. Guard action maker/processor execution per entity/action
A bad handler should not prevent other entities from updating.
- Catch and log with context (`action type`, `entity id`, `action payload`).
- Decide policy: drop action, force idle, or remove entity's action progress.

### C. Add a failure policy for repeated script errors
To avoid log spam and repeated exceptions:
- Track consecutive failures per worker.
- After N failures, auto-`FADE` the worker or pause it and notify the user.

### D. Validate action objects returned by scripts
Before dispatching to handlers, validate minimal shape:
- `__type` is known
- `id` matches worker/entity as expected
- required fields exist (`v`, `target`, etc.)

This turns many exceptions into controlled error paths.

### E. Add tests
- Worker `tick()` throws -> other workers still tick.
- Handler throws -> frame continues and bad action is removed/contained.
- Invalid action object from script -> handled gracefully.

## Notes / Related Issues
- Closely related to spawn lifecycle error handling (`01-golem-spawn-lifecycle-leaks`).
- Better user-facing error reporting could be added in the editor/world UI later.
