# Runeburner

Runeburner is a work-in-progress, frontend-only browser game built with Vite, React, and TypeScript. Players write "incantations" (TypeScript scripts) that animate golems; a fixed-rate game loop ticks those scripts and resolves their actions against a mutable simulation (movement, mining, singing, combat). There is no backend — everything runs in the browser.

## Quick start

```sh
npm ci
npm run dev
```

Open http://localhost:5173/. Running the tests requires Playwright's Chromium browser to be installed.

## Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Vite dev server at `http://localhost:5173/` |
| `npm run build` | Typecheck (`tsc -b`) and production build into `dist/` |
| `npm run lint` | ESLint on `**/*.{ts,tsx}` |
| `npm run test:dev` | Vitest in browser mode (watch) |
| `npm run test:ci` | Headless Chromium Vitest run with coverage |

## Project structure

| Path | Role |
|---|---|
| `src/Game/` | Simulation runtime: tick loop, mutable `game` state, action handlers, pathfinding, script compilation/execution |
| `src/store/` | Redux Toolkit UI/editor state plus the `useGameSelector` bridge to simulation state |
| `src/Realm/` | Realm/map definitions, registration, and rewards |
| `src/Editor/` | Monaco editor and editor-visible script typings (`src/Editor/Editor/api.d.ts`) |
| `src/World/` | In-realm rendering and gameplay UI |
| `src/App/`, `src/Sidebar/`, `src/Yggdrasil/`, `src/Manual/`, `src/Melody/` | App shell, navigation, progression, and supporting UI |
| `src/types/` | Shared domain types (actions, entities, packed map/tile data, vectors) |
| `issues/` | Tracked codebase issues and known pitfalls |

## How the game works (high level)

Edit an incantation in the editor, then animate a golem to launch its `tick` function as a worker script (transpiled with `esbuild-wasm` and imported from a blob URL). Each game tick runs every worker to produce an `Action`, converts actions into progress via `maker` handlers, and advances them via `processor` handlers that mutate simulation state. The goal is to use those scripted actions to satisfy the active realm's goals (shown in-game); when every goal passes, the realm is marked complete and rewards can be claimed. React components observe simulation state through `useGameSelector`. See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the full pipeline and contracts.

## Documentation

| Doc | Use it for |
|---|---|
| [`README.md`](./README.md) | Project overview and entrypoint (this file) |
| [`AGENTS.md`](./AGENTS.md) | Working rules, invariants, and validation checklist for coding agents |
| [`ARCHITECTURE.md`](./ARCHITECTURE.md) | How startup, the tick loop, state, actions, and script execution actually work |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Setup, validation, and where to make common changes |
| [`docs/README.md`](./docs/README.md) | Index of docs and code-as-contract locations |
| [`issues/README.md`](./issues/README.md) | Known pitfalls and backlog writeups |

The script-facing API is currently defined in code across [`src/Game/RS.ts`](./src/Game/RS.ts) (implementation), [`src/Game/proxy.ts`](./src/Game/proxy.ts) (entity binding), and [`src/Editor/Editor/api.d.ts`](./src/Editor/Editor/api.d.ts) (editor typings). A dedicated `docs/script-api.md` is tracked in [`issues/13-script-runtime-api-contract-doc-missing/README.md`](./issues/13-script-runtime-api-contract-doc-missing/README.md).

## Deployment

GitHub Pages deployment is manual: trigger the [`Deploy` workflow](./.github/workflows/deploy.yml) via `workflow_dispatch` in GitHub Actions. It runs `npm ci` and `npm run build`, then publishes `dist/`. There is no automatic CI workflow on push/PR.
