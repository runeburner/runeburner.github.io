# Unsafe LocalStorage Parsing and Monaco Model Guard Gaps

## Summary
Several pieces of persisted client state are read from `localStorage` without robust validation/error handling. Corrupted values can crash startup or leave the app in a bad state. The Monaco model slice also assumes a valid selected model in some reducers, which can throw when no model is selected.

## Impact
- **Startup/runtime crashes** from malformed JSON in localStorage.
- **Broken editor interactions** when reducers index `selected = -1`.
- **Poor recovery UX:** users may need to manually clear browser storage.
- **Fragile persistence:** future schema changes can break existing saved data.

## Affected Areas
- `src/store/incantations.ts` (JSON parse of saved incantations)
- `src/Editor/EditorSettings.ts` (JSON parse of editor settings)
- `src/i18n/i18n.ts` / `src/i18n/I18NPicker.tsx` (language key reads)
- `src/debug.ts` and `src/Cheat/*` (numeric/string localStorage reads; partial validation only)
- `src/store/monacoModels.ts` (reducers assume selected model exists)

## Evidence (Current Behavior)

### 1) Incantations state parses localStorage without try/catch
`src/store/incantations.ts`:
```ts
const localState = localStorage.getItem(INCANTATION_KEY);
if (localState !== null) return JSON.parse(localState);
```
If the JSON is corrupted/truncated/manually edited, `JSON.parse` throws during store initialization.

### 2) Editor settings parse localStorage without try/catch
`src/Editor/EditorSettings.ts`:
```ts
const ls = localStorage.getItem(LOCAL_STORAGE_KEY);
if (ls === null || ls === "") return defaultOptions;
const opts = JSON.parse(ls);
if (typeof opts !== "object") return defaultOptions;
return opts;
```
Issues:
- No `try/catch` around `JSON.parse`.
- Validation only checks `typeof opts !== "object"` (allows `null`, arrays, wrong shapes).

### 3) Monaco reducers index selected model without bounds checks
`src/store/monacoModels.ts`:
- `initialState.selected` is `-1`
- `setCurrentModelDirty` / `setCurrentModelClean` do:
  ```ts
  state.incantations[state.selected].isDirty = ...
  ```
  When no model is selected (or index is stale), this throws.

Other reducers are more defensive (`closeModel`, `selectModel`, `closeModalByName`), so behavior is inconsistent.

### 4) Debug/cheat localStorage reads are only partially validated
Examples:
- `src/debug.ts` validates `GLOBAL_SPEED_UP` numeric parsing, but auto-load realm value is used as-is.
- `src/Cheat/GlobalSpeedUp.tsx` parses float but only rejects `<= 0`; `NaN` can slip through.
- `src/Cheat/AutoLoadRealm.tsx` trusts stored realm ID string.

These are lower severity than JSON parse crashes but still contribute to fragile persistence.

## Reproduction Scenarios (Manual)
1. **Corrupted incantations JSON**
   - Set `RUNEBURNER_INCANTATIONS` in localStorage to `{bad json`.
   - Reload app.
   - Store initialization crashes.

2. **Corrupted editor settings JSON**
   - Set editor settings key to invalid JSON.
   - Open editor page / initialize settings.
   - App throws.

3. **No selected Monaco model**
   - Trigger `setCurrentModelDirty/Clean` when `selected === -1` (e.g. via editor hook timing/state edge case).
   - Reducer throws while indexing.

## Suggested Fix

### A. Add safe JSON parse helpers
Create a small utility (e.g. `safeParseJSON<T>(raw, fallback, validate?)`) that:
- catches parse errors
- validates shape/type
- returns fallback on failure
- optionally logs a warning and clears invalid storage key

Use it in `incantations.ts` and `EditorSettings.ts`.

### B. Validate persisted shapes (not just `typeof object`)
For incantations:
- ensure value is a plain object
- ensure keys are strings and values are strings

For editor settings:
- ensure object is non-null and not array
- validate known fields (`fontSize` number > 0, `theme` string, etc.)
- merge with defaults (so missing fields don’t break)

### C. Guard Monaco reducers against invalid selection
In `setCurrentModelDirty/Clean`:
- return early if `selected < 0` or out of range
- or no-op when there is no current model

Also consider a helper `getCurrentModel(state)`.

### D. Harden numeric/string parsing in debug/cheat code
- Treat `NaN`/`Infinity` as invalid for speed.
- Clamp to safe ranges (e.g. min speed).
- When auto-loading a realm ID, verify it exists before persisting/using it (and clear invalid value).

### E. Add tests
- Invalid JSON for incantations falls back to defaults.
- Invalid editor settings falls back/merges defaults.
- Dirty/clean reducers no-op when no selection.
- Speed parser rejects `NaN`/empty/negative values.

## Notes / Related Issues
- This is a good "quick win" hardening pass with low gameplay risk.
- Consider surfacing a small non-blocking warning when storage is reset due to corruption.
