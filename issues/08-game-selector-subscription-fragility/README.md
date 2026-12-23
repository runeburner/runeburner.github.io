# Game Selector Subscription Fragility (`useGameSelector`)

## Summary
The custom game-state subscription system (`useGameSelector` / `runGameSelectors`) works for the current codebase but has some fragile patterns: selector/equality function identity affects subscriptions, subscriptions are stored in a mutable array that is iterated while being mutated by unmounts, and selectors run globally on every game tick regardless of which part of the UI needs them.

## Impact
- **Unnecessary resubscriptions/renders risk:** inline selectors or inline equality functions create new identities and can cause avoidable effect churn.
- **Potential missed/duplicate notifications during mutation:** unsubscribing swaps array elements while the subscription list may be iterated in the same tick cycle.
- **Scaling/performance limits:** every selector runs on every tick (`runGameSelectors()`), which can become costly as UI grows.
- **Harder to reason about correctness:** custom subscription semantics are undocumented.

## Affected Areas
- `src/store/gameRedux.ts` (`useGameSelector`, `runGameSelectors`, subscribe/unsubscribe)
- `src/Game/worker.ts` (calls `runGameSelectors()` every tick)
- Components using `useGameSelector(...)` across `src/World`, etc.

## Evidence (Current Behavior)

### 1) Effect depends on selector and equality function identities
`useGameSelector` does:
```ts
useEffect(() => {
  const check = ...
  subscribe(check);
  return unsubscribe(check);
}, [f, eq]);
```
This is correct if `f`/`eq` are stable, but many call sites naturally pass inline lambdas. That causes unsubscribe/resubscribe on renders where the selector logic is unchanged.

### 2) Unsubscribe mutates the live subscription array via swap-remove
`unsubscribe()` finds the index and replaces it with the last element:
```ts
subscriptions[found] = subscriptions[subscriptions.length - 1];
subscriptions.length -= 1;
```
`runGameSelectors()` iterates the same array with a `for...of` loop:
```ts
for (const sub of subscriptions) sub(game);
```
If subscriptions are added/removed during iteration (e.g. selector effect cleanup/re-run triggered by React lifecycle around ticks), iteration order can skip or repeat subscribers.

### 3) All selectors run on every game tick
`worker.ts` calls `runGameSelectors()` at the start of every tick (fixed-rate). Every subscribed selector executes, even if no relevant state changed for most consumers.

### 4) Equality is optional but easy to misuse
The hook defaults to `===` (`trieq`). For selectors returning arrays/objects, callers must pass `arrayShallowEquals` or a custom comparator. This is easy to forget and can produce noisy rerenders.

## Reproduction Scenarios (Code-Level / Profiling)
1. **Inline selector churn**
   - Use `useGameSelector((g) => g.foo)` inline in a component that rerenders for unrelated reasons.
   - Observe effect cleanup/setup resubscribing (can be seen with profiling/logging).

2. **Subscription mutation during iteration**
   - Mount/unmount components that subscribe while ticks are running.
   - Inspect for missed updates or duplicate selector calls (timing-dependent).

3. **Scaling cost**
   - Add many selectors and profile tick time; all selectors execute each frame.

## Suggested Fix

### A. Stabilize subscription behavior
- Store subscriptions in a `Set` or in an array but iterate over a snapshot (`[...subscriptions]` or copied list) in `runGameSelectors()`.
- Make unsubscribe safe when called twice.

### B. Reduce dependence on function identity
Options:
- Accept that callers must memoize selectors/comparators (document this clearly).
- Or store latest `f`/`eq` in refs inside the hook and subscribe once (with careful semantics).

Example pattern:
- `useEffect(() => { selectorRef.current = f; eqRef.current = eq; })`
- subscribe a stable callback once.

### C. Consider selector scoping / batching
Not urgent now, but if UI grows:
- split selectors by domain (entities/resources/ui)
- or batch notifications (requestAnimationFrame) instead of per-tick synchronous fanout

### D. Document the contract
Add a short doc comment explaining:
- selectors run every tick
- selector must be pure
- comparator required for non-primitive returned values
- subscription timing relative to gameTick

### E. Add tests
- subscriber receives updates when selected value changes
- comparator prevents rerender when equivalent
- unsubscribe during notification does not skip other subscribers
- resubscribe behavior is predictable

## Notes / Related Issues
- This is more of a maintainability/perf risk than an immediate gameplay bug.
- Any fix should be careful not to change UI timing semantics.
