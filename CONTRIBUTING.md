# Contributing

Short practical guide for making changes to Runeburner. For the runtime invariants and tick/script contracts, read [`AGENTS.md`](./AGENTS.md); for how the system works, read [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## Setup and commands

Run `npm ci`, then `npm run dev` and open http://localhost:5173/. See [`README.md`](./README.md#scripts) for the full script list. Tests use Vitest in Playwright's Chromium browser, so install the browser before running them.

## Validation before committing / opening a PR

- `npm run lint` for code changes (ESLint checks `**/*.{ts,tsx}` only; Markdown is not checked).
- `npm run test:ci` for logic or gameplay changes; add or update `*.spec.ts(x)` tests where practical.
- `npm run build` for type, build-config, or public API changes.

## Change guidelines

- Prefer targeted fixes over broad refactors; preserve the public script API and action semantics unless the task explicitly changes them.
- Do not break the tick pipeline or the action `maker`/`processor` contract in `src/Game/worker.ts` and `src/Game/actionHandlers/*`, and do not unify the mutable `game` singleton (`src/Game/game.ts`) into Redux.
- Keep the script API in sync across `src/Game/RS.ts`, `src/Game/proxy.ts`, `src/Game/validation.ts`, `src/Editor/Editor/api.d.ts`, and [`docs/script-api.md`](./docs/script-api.md).
- Check [`issues/`](./issues/README.md) for a writeup of the system you are changing before making behavioral edits; several known pitfalls are documented there.
- When contracts change (tick pipeline, action handlers, `game` state, map packing, `RS` API, or npm scripts), update `AGENTS.md`, `ARCHITECTURE.md`, and relevant docs (including `docs/script-api.md` for script changes) in the same change.

## Where to add things

| Change | Touch these places |
|---|---|
| New action | Type unions in `src/types/actions.ts`, handler in `src/Game/actionHandlers/*`, dispatch in `src/Game/worker.ts`, `src/Game/RS.ts`, `src/Editor/Editor/api.d.ts`, validation, rendering, and tests |
| New entity or tile | `src/types/*`, action handlers/validation, rendering, `RS` API and editor typings as needed |
| New realm or map | `src/Realm/*` plus registration/import in `src/main.tsx` |
| New UI/editor state | Redux slices in `src/store/*` (simulation state belongs in `src/Game/game.ts`, not Redux) |

## Documentation

Use links instead of duplicating the same instructions across files: `README.md` is the overview/entrypoint, `AGENTS.md` holds agent working rules, `ARCHITECTURE.md` describes system behavior, and [`docs/README.md`](./docs/README.md) indexes the docs and code-as-contract locations.
