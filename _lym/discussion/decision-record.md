## Goal

```markdown
Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

`lym fabric clone` of a repository holding package.json, package-lock.json and vitest tests leaves gate.scoper none and no tiers. The operator then sets, from docs/typescript-hub.md, the scoper, the build command, a whole tier0 block, inert paths, refuse_raw, the farm keys and lenses.lens_set. A preset per language row, applied on request, would replace the copying.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - preset-farm-keys-omitted-without-ruling (class decision, severity MEDIUM, open in rounds 1)
  - preset-push-failure-stops-and-misreports (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-2870b8 -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run hub-language-setup-by-hand: Gap accepted: the language presets set no farm key, since gate.farm.enabled is set as part of pairing a farm (docs/gate-farm.md, Pairing) and gate.farm.toolchains depends on the hub's farm, not on its language row; the code and both hub guides stay as they are.
<!-- /lym:ruling arbiter-r1-2870b8 -->
