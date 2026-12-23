# Rename Misleading `closeModalByName` Monaco Model Action

## Summary
`src/store/monacoModels.ts` exposes a reducer action named `closeModalByName`, but it closes a Monaco *editor model* (an open incantation tab/model in Redux state), not a UI modal. The name is misleading and easy to confuse with actual modal-close behavior.

This is a small naming/maintainability cleanup split from `issues/10-codebase-documentation-and-maintainability/README.md`.

## Impact
- **Confusing API:** "modal" vs "model" is easy to misread in code review and agent edits.
- **Wrong mental model:** contributors may assume this closes a popup component instead of mutating editor model state.
- **Low-risk but recurring friction:** the action sits next to `loadModel`/`closeModel`/`renameModel`, so the typo stands out and invites inconsistent usage.

## Affected Areas
- `src/store/monacoModels.ts` (action definition/export)
- `src/Editor/FileExplorer/FileSettingsModal/FileSettingsModal.tsx` (only current call site)

## Evidence (Current Behavior)
- `FileSettingsModal` is a real UI modal (`src/Editor/FileExplorer/FileSettingsModal/FileSettingsModal.tsx`) and closes via the `onClose` prop.
- On delete, the component dispatches `closeModalByName(name)` to remove the editor model entry from the `monacoModels` slice.
- In `src/store/monacoModels.ts`, `closeModalByName`:
  - finds an incantation/model by `name`
  - splices it from `state.incantations`
  - adjusts `state.selected` if needed

The state being mutated is editor model state, not modal visibility state.

## Suggested Fix
Rename the action to reflect actual behavior:

1. In `src/store/monacoModels.ts`
   - rename reducer key `closeModalByName` -> `closeModelByName`
   - update the exported action name accordingly

2. In `src/Editor/FileExplorer/FileSettingsModal/FileSettingsModal.tsx`
   - update import and dispatch call to `closeModelByName`

3. Optional (only if external/uncertain consumers appear later)
   - temporarily export an alias (`export const closeModalByName = closeModelByName`) for compatibility
   - not needed for the current internal-only usage (single known call site)

## Scope / Non-Goals
- No behavior change to modal UI.
- No behavior change to model deletion/removal semantics.
- No broader "modal/model" naming audit outside this specific action.

## Acceptance Criteria
- No `closeModalByName` references remain for this Redux action (unless an explicit compatibility alias is intentionally added).
- Delete flow in `FileSettingsModal` still removes the matching editor model and closes the modal.
- Names align with existing slice conventions (`loadModel`, `closeModel`, `selectModel`, `renameModel`).

## Validation
- `npm run lint`
- `npm run test:ci` (or targeted tests covering editor/store behavior if added)
- `npm run build`

## Suggested Priority
P3 (low risk, quick cleanup). Good to bundle with other small maintainability fixes.
