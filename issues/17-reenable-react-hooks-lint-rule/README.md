# Re-enable `react-hooks/rules-of-hooks` Lint Guardrail

## Summary
`eslint.config.js` globally disables `react-hooks/rules-of-hooks`. This removes an important React safety check and makes hook-order regressions easy to introduce, especially during UI refactors.

This issue is a focused split from `issues/10-codebase-documentation-and-maintainability/README.md` (item E).

## Impact
- **Hook regressions can slip in:** conditional/looped hook usage may not be caught by lint.
- **Harder debugging:** rules-of-hooks violations often produce confusing runtime behavior.
- **Weaker guardrails for contributors/LLMs:** lint currently gives a false sense of safety for React code.

## Affected Areas
- `eslint.config.js` (global rule override)
- React component/hook files under `src/**/*.tsx` and `src/**/*.ts` (audit targets)

## Evidence (Current Behavior)
In `eslint.config.js`:

```js
// This rule is good but it has false positives rendering it useless.
"react-hooks/rules-of-hooks": "off",
```

The config still extends `reactHooks.configs.recommended.rules`, but this explicit override disables the core rules-of-hooks check globally.

## Suggested Fix
Re-enable the rule and fix violations explicitly instead of suppressing globally.

### Recommended steps
1. **Audit current violations**
   - Temporarily remove/flip the override (or run ESLint with the rule enabled) to see actual failures.
   - Classify each failure as real bug vs. false positive.

2. **Fix real violations**
   - Refactor components/hooks so hooks are called unconditionally and in stable order.
   - Extract conditional logic inside hooks/components rather than conditionally calling hooks.

3. **Handle any true false positives narrowly**
   - Prefer code restructuring first.
   - If a suppression is absolutely necessary, use a local `eslint-disable-next-line react-hooks/rules-of-hooks` with a short justification at the specific site.
   - Do not reintroduce a global `off`.

4. **Restore guardrail in config**
   - Remove the global override (or set to `"error"` explicitly, depending on project convention).

## Scope / Non-Goals
- No UI feature changes.
- No broad component refactors unrelated to hook-rule compliance.
- Avoid global suppression as the "fix".

## Acceptance Criteria
- `eslint.config.js` no longer disables `react-hooks/rules-of-hooks` globally.
- `npm run lint` passes with the rule active.
- Any remaining suppression (if truly unavoidable) is local, minimal, and justified.

## Validation
- `npm run lint`
- `npm run test:ci` (if hook-related refactors touch tested UI behavior)
- `npm run build`

## Suggested Priority
P2 (medium risk, high leverage). Small config change, but may uncover real hook issues that need careful fixes.

## Notes
- Parent umbrella: `issues/10-codebase-documentation-and-maintainability/README.md`
- Related: `issues/09-repo-tooling-and-sanity-gaps/README.md` (tooling/guardrails)
