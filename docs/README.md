# Docs index

Start with [`README.md`](../README.md) for an overview of Runeburner. The docs are split by purpose:

| Doc | Purpose |
|---|---|
| [`AGENTS.md`](../AGENTS.md) | Working rules, commands, architecture invariants, and validation checklist for coding agents |
| [`ARCHITECTURE.md`](../ARCHITECTURE.md) | Factual description of startup, tick loop, state domains, action system, map data, script execution, and UI data flow |
| [`CONTRIBUTING.md`](../CONTRIBUTING.md) | Contribution workflow: setup, validation, where to make common changes |
| [`issues/README.md`](../issues/README.md) | Backlog of known issues and pitfalls (see especially `issues/01`–`issues/09` before changing gameplay or runtime code) |

## Code as contract

Some contracts currently live in source rather than in a dedicated doc:

- **Script (`RS`) API:** [`src/Game/RS.ts`](../src/Game/RS.ts) (implementation), [`src/Game/proxy.ts`](../src/Game/proxy.ts) (entity binding), [`src/Editor/Editor/api.d.ts`](../src/Editor/Editor/api.d.ts) (editor typings), [`src/Game/validation.ts`](../src/Game/validation.ts) (argument validation).
- **Actions:** [`src/types/actions.ts`](../src/types/actions.ts) and [`src/Game/actionHandlers/`](../src/Game/actionHandlers/).
- **Tick loop / goals:** [`src/Game/worker.ts`](../src/Game/worker.ts) — runs golem scripts into actions each fixed-rate tick and marks the realm complete when all active-realm goals pass.
- **State domains:** [`src/Game/game.ts`](../src/Game/game.ts) (mutable simulation singleton) and [`src/store/`](../src/store/) (Redux UI state + `useGameSelector` bridge).
- **Packed map data:** [`src/types/map.ts`](../src/types/map.ts) and [`src/Realm/`](../src/Realm/).

A dedicated script API reference (`docs/script-api.md`) is planned in [`issues/13-script-runtime-api-contract-doc-missing/README.md`](../issues/13-script-runtime-api-contract-doc-missing/README.md).
