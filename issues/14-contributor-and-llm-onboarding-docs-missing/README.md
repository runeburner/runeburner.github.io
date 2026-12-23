# Missing Contributor / LLM Onboarding Docs (`CONTRIBUTING.md` + README Doc Index)

## Summary
Beyond `AGENTS.md` and `ARCHITECTURE.md`, the repo is missing basic onboarding/docs-entrypoint files that help both humans and LLMs quickly find the right context. `README.md` is currently minimal and there is no `CONTRIBUTING.md` or docs index linking the project's runtime/script contracts.

## Impact
- **Slow onboarding:** new contributors/agents must infer workflow and project structure from source.
- **Context fragmentation:** relevant info is split across `README.md`, `issues/`, code, and (once added) architecture/agent docs.
- **Inconsistent contributions:** no documented expectations for validation, code areas, or where to document changes.
- **LLM misses constraints:** without a clear doc entrypoint, agents may not load the right files before editing.

## Affected Areas
- `README.md`
- Missing `CONTRIBUTING.md`
- Missing `docs/` index/README (optional but helpful)
- Cross-links to proposed docs/issues:
  - `AGENTS.md` (see `issues/11-llm-agent-guide-missing-agents-md`)
  - `ARCHITECTURE.md` (see `issues/12-architecture-doc-missing`)
  - script runtime docs (see `issues/13-script-runtime-api-contract-doc-missing`)

## Evidence (Current Behavior)
- `README.md` contains only a short dev startup snippet (`npm ci`, `npm run dev`, localhost URL).
- No `CONTRIBUTING.md` exists.
- No `docs/` directory exists.
- `issues/09-repo-tooling-and-sanity-gaps/README.md` already notes missing README depth and optional `CONTRIBUTING.md`, but does not define the LLM-focused documentation entrypoint structure.

## Suggested Fix
Add lightweight onboarding docs and make `README.md` the entrypoint that points to deeper context.

### 1) Expand `README.md` (entrypoint)
Add sections:
- **What is Runeburner** (1-2 paragraphs, current WIP status)
- **Quick start** (install/dev/build)
- **Scripts** (`dev`, `build`, `lint`, `test:dev`, `test:ci`)
- **Project structure** (high-level map of `src/Game`, `src/store`, `src/Realm`, `src/Editor`, `src/World`)
- **How the game works (high level)** (incantations -> golem worker scripts -> tick loop/actions)
- **Docs for contributors/LLMs** links:
  - `AGENTS.md`
  - `ARCHITECTURE.md`
  - `docs/script-api.md` (or chosen location)
  - `issues/README.md` and key issue areas
- **Deployment note** (GitHub Pages workflow is manual via `workflow_dispatch`)

### 2) Add `CONTRIBUTING.md` (short, practical)
Include:
- Setup and common commands
- Expected validation before PR/commit:
  - `npm run lint`
  - `npm run test:ci` (when relevant)
  - `npm run build` (for type/build changes)
- Coding/change guidelines:
  - keep script API/runtime contracts in sync
  - avoid breaking action handler contract
  - prefer targeted fixes; note known pitfalls in `issues/`
- Where to add things:
  - new action type -> `src/types/actions.ts`, handler, worker dispatch, RS/editor typings as needed
  - new realm/map -> `src/Realm/*` + registration/import
  - new UI state -> `src/store/*`
- How to document behavior changes (update `ARCHITECTURE.md` / script API docs when contracts change)

### 3) Add a docs index (optional)
If docs grow beyond a couple files, add `docs/README.md` that links to:
- architecture
- script API/runtime contract
- gameplay/system notes (future)
- known issue clusters in `issues/`

### 4) Keep docs DRY (avoid drift)
- `README.md` = entrypoint/overview
- `AGENTS.md` = agent working rules/checklists
- `ARCHITECTURE.md` = system design/runtime behavior
- `CONTRIBUTING.md` = contribution workflow
- Use links instead of duplicating the same instructions in every file

## Suggested Priority
P2 (after `AGENTS.md` and `ARCHITECTURE.md`, but still high leverage). This makes the core docs discoverable and reduces repeated context hunting.

## Notes
- This issue overlaps partially with `issues/09-repo-tooling-and-sanity-gaps/README.md` and `issues/10-codebase-documentation-and-maintainability/README.md`; it is intentionally focused on documentation entrypoints and LLM/human onboarding flow.
