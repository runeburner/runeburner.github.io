# Missing `AGENTS.md` (LLM/Coding-Agent Working Guide)

## Summary
The repository has no `AGENTS.md` (or equivalent agent instructions file). For this codebase, that means an LLM/coding agent has to infer critical project-specific rules from code, which increases the chance of incorrect refactors (especially around the mutable game loop, action system, and script runtime).

## Impact
- **Higher risk of agent mistakes:** agents may "clean up" architecture in ways that break runtime behavior (e.g., converting mutable singleton game state to Redux-style immutable patterns).
- **Slower ramp-up:** agents spend time rediscovering commands, folder roles, and invariants.
- **Inconsistent changes:** no shared do/don't guidance for tests, naming, or safe edit scope.
- **Repeated regressions:** known pitfalls already documented in `issues/` are easy to miss without a central guide.

## Affected Areas
- Root docs (missing `AGENTS.md`)
- Developer/agent workflow for all areas, especially:
  - `src/Game/worker.ts` (tick loop/order)
  - `src/Game/game.ts` (mutable singleton state model)
  - `src/Game/actionHandlers/*` (action contract)
  - `src/Game/launch_golem.ts` + `src/Game/RS.ts` (script runtime contract)
  - `src/store/*` (Redux UI state vs game simulation state)

## Evidence (Current Behavior)
- No `AGENTS.md` exists in the repo root.
- `README.md` is minimal and only includes basic dev startup commands.
- `issues/10-codebase-documentation-and-maintainability/README.md` already identifies undocumented system contracts and missing architecture notes.
- The project contains non-obvious runtime patterns that are easy to misinterpret without guidance:
  - `src/main.tsx` imports `./Game/worker` for side effects (starts game loop).
  - `src/Game/game.ts` exports a mutable singleton (`game`) used across systems.
  - `src/Game/worker.ts` uses a specific tick pipeline and action maker/processor semantics.
  - `src/Game/launch_golem.ts` transpiles and dynamically imports user scripts.

## Why This Matters in This Repo (Specific Examples)
- **Action contract is implicit:** makers return `null | true | ActionProgress`; processors return `boolean` (delete action when `true`). A wrong assumption can break all actions.
- **State model is mixed by design:** Redux is used for UI/editor state, while simulation state lives in a mutable `game` object. Agents often try to "unify" this incorrectly.
- **Map data is packed manually:** tile access uses `ValuesPerTile` and `Offset` into `Int32Array` planes; off-by-one/bounds mistakes are easy.
- **Script API is a runtime contract:** user code is expected to expose `tick(rs)` and return actions from `rs.act.*`.

## Suggested Fix
Create an `AGENTS.md` in the repo root with concise, project-specific instructions.

### Recommended `AGENTS.md` sections (with concrete content)
1. **Project overview (short)**
   - "Runeburner" browser game (Vite + React + TypeScript)
   - Core loop: edit incantation -> animate golem -> worker ticks actions in game loop -> golem actions satisfy active realm goals (realm completes when all goals pass) -> React observes state via `useGameSelector`

2. **Commands**
   - Install: `npm ci`
   - Dev: `npm run dev` (Vite, default `http://localhost:5173/`)
   - Lint: `npm run lint`
   - Build: `npm run build`
   - Tests (interactive/dev): `npm run test:dev`
   - Tests (CI): `npm run test:ci`

3. **Repo map (what lives where)**
   - `src/Game/`: simulation runtime, game loop, actions, pathing, script execution
   - `src/store/`: Redux slices for UI/editor/manual/sidebar state
   - `src/Realm/`: realm/map definitions and progression
   - `src/World/`, `src/App/`, `src/Editor/`: rendering/UI/editor components
   - `src/types/`: shared domain types (actions/entities/map/etc.)
   - `issues/`: tracked codebase issues / backlog

4. **Architecture invariants (do not break)**
   - `src/Game/worker.ts` tick order:
     1. `runGameSelectors()`
     2. stop if paused / no realm
     3. tick workers to produce actions
     4. convert actions via action `maker`
     5. process action progress via `processor`
     6. check realm completion
   - Action handler contract (`src/Game/actionHandlers/*`):
     - `maker(action) -> ActionProgress | true | null`
       - `null`: remove action
       - `true`: keep action as-is (no progress object change)
       - object: store/update progress
     - `processor(rate, entity, progress) -> boolean`
       - `true`: delete action/progress
       - `false`: keep
   - `game` (`src/Game/game.ts`) is a mutable singleton and is intentionally used by runtime systems.
   - Map tiles are stored in `Int32Array` with `ValuesPerTile = 2` and offsets in `src/types/map.ts`.

5. **Script/runtime contract (high-risk area)**
   - User scripts are transpiled with esbuild-wasm (`src/Game/esbuild.ts`) and imported from a blob URL (`src/Game/launch_golem.ts`).
   - Script entrypoint shape: `export const tick = (rs) => ...` returning an action.
   - `RS` API is defined across `src/Game/RS.ts`, `src/Game/proxy.ts`, and `src/Editor/Editor/api.d.ts` (keep them in sync when changing).
   - Be mindful of cleanup/lifecycle (workers, blob URLs, realm transitions) when editing script loading code.

6. **Change guidelines for agents**
   - Prefer targeted fixes over broad refactors.
   - Preserve public script API and action semantics unless the task explicitly changes them.
   - When touching gameplay logic, also check for matching issue writeups in `issues/`.
   - If adding new actions/entities/tiles, update all relevant type unions, handlers, rendering, and validation paths.

7. **Validation checklist**
   - Run `npm run lint` for code changes
   - Run `npm run test:ci` for logic changes (or at least targeted tests)
   - Run `npm run build` when changing types/build config/public API

8. **Known pitfalls (link to issues)**
   - `issues/01` spawn/lifecycle leaks
   - `issues/02` unhandled tick/script errors
   - `issues/03` worker/blob cleanup
   - `issues/04` pathfinding bounds/heap
   - `issues/05` realm transition state leaks

## Suggested Priority
P1 (high ROI). This is a small docs addition that reduces costly agent mistakes immediately.

## Notes
- Keep `AGENTS.md` specific and practical (commands + invariants + pitfalls). Avoid generic boilerplate.
- If `CLAUDE.md` / `.cursorrules` are added later, they should point to `AGENTS.md` as the source of truth to prevent drift.
