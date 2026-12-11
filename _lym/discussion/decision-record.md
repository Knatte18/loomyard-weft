## Goal

```markdown
Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

`lym fabric clone` of two empty-of-lym repositories logged two warnings from hubreconcile: a reinterpretation flagged loom.code.auto_accept and the unset orch.remote_control, then that no notifier is installed so the orch is not mailed. The hub had no earlier values whose meaning could change. A hub that writes its config for the first time should record the reinterpretations as applied and say nothing.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - change-description-claims-unmade-fix (class consistency, severity MEDIUM, open in rounds 1)
  - docs-misstate-new-hub-first-write (class consistency, severity MEDIUM, open in rounds 1)
  - test-fixture-not-clone-produced-state (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
