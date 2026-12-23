# Repo Tooling and Sanitation Gaps

## Summary
The repository has the basics for local dev (Vite + TypeScript + ESLint + Vitest configs) but is missing several common quality/sanitation mechanisms. This makes regressions easier to introduce and slows down onboarding/debugging, especially for a WIP project.

## Impact
- **Regressions slip in more easily** (no CI checks for lint/tests/typecheck).
- **Inconsistent local workflows** (missing scripts/conventions).
- **Harder onboarding** (minimal README, no architecture/dev notes).
- **Type/tooling drift** (React version/types mismatch).

## Affected Areas
- `README.md`
- `package.json`
- `.github/workflows/deploy.yml`
- `.gitignore`
- `eslint.config.js`
- `tsconfig.app.json`
- Project docs/tooling (missing files)

## Evidence (Current Behavior)

### 1) README is minimal
`README.md` only documents basic dev startup (`npm ci`, `npm run dev`, localhost URL).
Missing:
- project overview / game concept
- scripts reference (`lint`, `test:dev`, `test:ci`, `build`)
- typecheck instructions
- folder structure overview
- deployment notes (GitHub Pages workflow/manual dispatch)

### 2) No CI quality workflow
Only `.github/workflows/deploy.yml` exists, and it is manual (`workflow_dispatch`) and only builds/deploys.
No CI workflow runs on push/PR for:
- lint
- tests
- typecheck/build verification

### 3) Package scripts are incomplete / inconsistent
`package.json` scripts include `dev`, `build`, `lint`, `test:dev`, `test:ci` but no `typecheck`.
Also:
- `build` runs `tsc -b && vite build` (fine) but there is no standalone typecheck script for quick local/CI use.
- React is `^19.2.0` but `@types/react` / `@types/react-dom` are `^18.x`.

### 4) Lint/TS config choices hide issues
- `eslint.config.js` disables `react-hooks/rules-of-hooks` globally (`"react-hooks/rules-of-hooks": "off"`), which removes an important class of checks.
- `tsconfig.app.json` sets `noUnusedLocals` and `noUnusedParameters` to `false`, allowing dead code/unused args to accumulate.

### 5) Missing common sanitation files
Not present (based on repo root scan):
- `.editorconfig`
- Prettier config / formatting script
- pre-commit hooks (e.g. Husky + lint-staged)
- `CONTRIBUTING.md` (optional, but useful)
- `LICENSE` (if this is intended to be open/shared)

### 6) `.gitignore` appears template-derived
`.gitignore` contains entries that look copied from a generic template (`TODOs.md`, `playground-temp`, `explorations`, etc.) and may not match this project's actual needs. Not harmful by itself, but worth cleaning up for clarity.

## Suggested Fix

### A. Expand README (high leverage)
Add sections for:
- What Runeburner is (short)
- Current status (WIP)
- Setup/dev commands
- Scripts table
- Testing/linting/typechecking
- Project structure (src/Game, src/Realm, src/Editor, etc.)
- Deployment (manual GitHub Pages workflow)

### B. Add CI checks (PR/push)
Create a CI workflow (e.g. `.github/workflows/ci.yml`) that runs:
- `npm ci`
- `npm run lint`
- `npm run test:ci`
- `npm run build` (or `npm run typecheck` + build)

Keep deploy workflow separate.

### C. Improve package scripts
Add at least:
- `"typecheck": "tsc -b --pretty false"` (or equivalent)
- optionally `"check": "npm run lint && npm run typecheck && npm run test:ci"`

Also align React type packages with React 19 (or pin React to 18 intentionally, but be consistent).

### D. Re-enable important lint rules / tighten TS where practical
- Re-enable `react-hooks/rules-of-hooks` (fix any violations explicitly).
- Consider re-enabling `noUnusedLocals`/`noUnusedParameters` once cleanup is done, or enable in CI-only config first.

### E. Add lightweight formatting/sanitation tooling
- `.editorconfig` for line endings/indentation basics
- Prettier (or Biome) with a `format` script
- Optional pre-commit hook for lint/format/typecheck on staged files

### F. Clarify licensing / contribution expectations
- Add `LICENSE` if appropriate
- Add a short `CONTRIBUTING.md` if you expect collaborators

## Suggested Priority
1. CI workflow + `typecheck` script (fast ROI)
2. README expansion
3. React types/version alignment
4. Lint/TS tightening
5. Formatting/pre-commit hooks
