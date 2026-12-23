# Pathfinding Bounds and Heap Correctness Issues (A*)

## Summary
The A* pathfinding implementation has several correctness issues: out-of-bounds neighbor checks use an off-by-one boundary, the open-set heap is updated with the wrong heapify direction when a node's priority improves, and diagonal movement is allowed without corner-cutting protection. These can cause incorrect paths, runtime indexing issues, or inefficient/invalid navigation behavior.

## Impact
- **Potential out-of-bounds map access** when pathing near map edges.
- **Suboptimal or incorrect paths** due to broken heap priority invariants.
- **Unnatural/invalid movement** through diagonal corner squeezes.
- **Hard-to-reproduce movement bugs** because failures depend on map geometry and queue state.

## Affected Areas
- `src/Game/path.ts` (`aStarPath`)
- `src/Game/heap.ts` (min-heap implementation used by pathfinding)
- `src/types/map.ts` / map bounds semantics (`bounds = [minX, minY, width, height]` in practice)
- `src/Game/game.ts` (`tileAt`, bounds usage)

## Evidence (Current Behavior)

### 1) Off-by-one bounds check
`aStarPath()` currently rejects neighbors using:
```ts
const isOutsideBounds =
  neighbor[0] < 0 ||
  neighbor[1] < 0 ||
  neighbor[0] > game.plane.bounds[2] ||
  neighbor[1] > game.plane.bounds[3];
```
But valid tile coordinates are `0 <= x < width` and `0 <= y < height`.  
Using `>` allows `x === width` and `y === height`, which are out of range for a grid indexed by width/height.

### 2) Open-set decrease-key uses `heapifyDown()` instead of up-heap
When a better path to an already-open neighbor is found:
```ts
if (!openSet.includes(hashedNeighbor)) openSet.insert(hashedNeighbor);
else openSet.heapifyDown();
```
If the neighbor's `fScore` decreased, the node may need to move **up** the heap, not down. Calling `heapifyDown()` can leave the heap in a bad order relative to the updated priority.

This can cause:
- non-min node extraction order
- missed optimal paths
- inconsistent behavior depending on heap shape

### 3) Diagonal movement has no corner-blocking guard
The neighbor list includes all 8 directions (diagonals + cardinals). Diagonal moves are accepted if the destination tile is walkable/unoccupied, but there is no check that the two adjacent cardinal tiles are passable.
This allows diagonal corner-cutting through blocked corners (common pathfinding bug).

### 4) Minor correctness/robustness concerns in path construction/use
- `reconstruct_path()` uses `cameFrom.get(current)!` (non-null assertion) inside a loop; safe if invariants hold, but brittle.
- `aStarPath()` builds neighbor objects/arrays per iteration (not a bug, but hot-path overhead).

## Reproduction Scenarios (Manual)
1. **Edge pathing**
   - Create/use a map where the goal or path runs along the right/bottom edge.
   - Command a golem to move near edge coordinates.
   - Observe out-of-range access or invalid path behavior.

2. **Corner squeeze**
   - Place blocking tiles/entities so a diagonal shortcut would cut a corner.
   - Request movement diagonally past the corner.
   - Observe whether pathfinder allows the diagonal step.

3. **Suboptimal path / inconsistent node expansion**
   - Construct a map where a better route is discovered after a node is already in open set.
   - Step through pathfinding to confirm heap order after score decrease.

## Suggested Fix

### A. Fix bounds check (off-by-one)
Use `< width` / `< height` semantics consistently:
```ts
const isOutsideBounds =
  neighbor[0] < 0 ||
  neighbor[1] < 0 ||
  neighbor[0] >= game.plane.bounds[2] ||
  neighbor[1] >= game.plane.bounds[3];
```

### B. Fix decrease-key behavior in heap/open set
When an existing node's priority decreases, restore heap order upward.
Options:
- Add `decreaseKey(...)` / `heapifyUp(index)` support to `MinHeap`.
- Track node indices inside the heap for efficient decrease-key.
- Simpler (less efficient) fallback: reinsert and allow duplicates with stale-entry skipping.

### C. Prevent diagonal corner-cutting
Before accepting a diagonal neighbor `(dx, dy)`, require both adjacent cardinal cells to be passable (or at least not blocked by walls/occupancy, depending on game rules).

### D. Add pathfinding unit tests (high value)
Test cases to add:
- start/goal on edges (no out-of-bounds)
- blocked corner cannot be diagonally cut
- improved score for open-set node chooses optimal route
- no path returns `null`
- occupied goal/near-goal behavior matches intended rules

### E. Document coordinate/bounds conventions
Add a short comment near `aStarPath()` and/or map helpers documenting:
- coordinate system
- bounds meaning (`[minX,minY,width,height]`)
- valid index ranges

## Notes / Related Issues
- Movement/pathing is central to worker scripts (`MOVE_NEXT_TO`) so this issue affects many gameplay scenarios.
- If bounds handling is centralized later, also audit `tileAt`, `setTileAt`, `canSeeTile`, and `updateFoW` for consistent range checks.
