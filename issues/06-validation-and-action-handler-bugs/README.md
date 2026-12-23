# Validation and Action Handler Bugs (Type Guard / Invalid Action Semantics)

## Summary
Several small but important correctness issues exist in action validation and action handlers. The most obvious is a broken `isNumber` type guard. There are also handler semantics issues (e.g. returning "keep existing progress" for invalid SMASH actions) that can mask bad state and make debugging harder.

## Impact
- **Reduced type safety:** invalid runtime values can slip through TypeScript narrowing.
- **Hidden bugs:** handlers may silently do the wrong thing instead of failing clearly.
- **Harder debugging:** rendering catches errors that should be prevented by state invariants.
- **Inconsistent action contracts:** makers/processors do not follow a consistent "invalid vs continue" convention.

## Affected Areas
- `src/Game/validation.ts`
- `src/Game/actionHandlers/smash.ts`
- `src/Game/actionHandlers/move_next_to.ts`
- `src/Game/RS.ts` (validation usage)
- `src/World/World/Render/Action.ts` (error masking in render)
- `src/types/actions.ts` (action contracts)

## Evidence (Current Behavior)

### 1) `isNumber` type guard is incorrect
`src/Game/validation.ts`:
```ts
export const isNumber = (v: unknown): v is string => typeof v === typeof 0;
```
Problems:
- Returns `v is string` but checks for number.
- This defeats type narrowing and can mislead future code.

### 2) `SMASH` maker returns `true` for invalid "new action" cases
`src/Game/actionHandlers/smash.ts`:
- If there is already a SMASH progress: returns `true` (ok).
- If no SMASH progress exists but the golem is missing/wrong type, it returns `true`.
- If target is missing or out of range, it returns `null` (correct for invalid action).

Returning `true` means "keep existing progress", but there may be no valid existing progress to keep. This is semantically inconsistent and can hide bad state.

### 3) `MOVE_NEXT_TO` path reuse/equality checks are weak
`src/Game/actionHandlers/move_next_to.ts`:
- When already moving, it reuses `old.path` without validating the next node/occupancy/path still makes sense in that moment.
- The "same path" check compares entries but not path length:
  ```ts
  old.path.every((v, i) => path[i].length === v.length && eq(path[i], v))
  ```
  If lengths differ, this can return incorrect results.

### 4) Renderer catches and logs SMASH render errors
`src/World/World/Render/Action.ts` wraps `renderSmash` in `try/catch` and `console.error(err)`.
- This prevents a crash but masks underlying state bugs (e.g. missing target entity).
- The root cause should be prevented by stricter invariants/validation.

### 5) Validation coverage is partial and inconsistent
- Some handlers validate args (`isArgs` for vec/number), others rely on implicit assumptions.
- Action payloads from user scripts are not centrally validated before dispatch.

## Reproduction Scenarios (Manual / Code-Level)
1. **Type guard issue (code-level)**
   - Use `isNumber` in a new code path and observe incorrect TypeScript narrowing.

2. **Invalid SMASH action state**
   - Trigger SMASH on a missing/invalid target/golem state transition.
   - Observe inconsistent return semantics (`true` vs `null`) depending on branch.

3. **Path reuse edge case**
   - Compare old/new paths of different lengths in a debugger/test.
   - Observe equality check can behave incorrectly.

## Suggested Fix

### A. Fix type guards in `validation.ts`
- `isNumber` should return `v is number` (and check number).
- Consider also checking `Number.isFinite(v)` if `NaN`/`Infinity` are invalid inputs.
- Consider making `isVec` validate tuple length exactly 2.

### B. Standardize maker return semantics
Document and enforce:
- `return null` => action invalid / cannot create progress (drop it)
- `return true` => existing progress is valid and unchanged
- `return ActionProgress` => replace/set progress

Then update `SMASH` (and audit others) so "no valid progress exists" never returns `true`.

### C. Harden `MOVE_NEXT_TO` path handling
- Compare path lengths before element-wise comparison.
- Revalidate reused path when needed (e.g. next step blocked/occupied).
- Consider explicit helper for path equality.

### D. Replace renderer try/catch with invariant-safe rendering
- Guard for missing target entity before dereferencing.
- If target is missing, skip drawing (and optionally log once in dev).
- Keep rendering code non-throwing by construction.

### E. Add central action-shape validation
Validate script-returned actions before handler dispatch:
- known `__type`
- correct `id`
- required fields and field types

### F. Add tests
- `validation.ts` type guard unit tests (including bad inputs).
- SMASH maker returns `null` for invalid new action cases.
- MOVE_NEXT_TO path equality with different lengths.
- Renderer handles missing target without throwing.

## Notes / Related Issues
- Related to game tick resilience (`02-game-tick-unhandled-script-errors`) because better validation prevents avoidable exceptions.
- Related to pathfinding/movement correctness (`04-pathfinding-bounds-and-heap-correctness`).
