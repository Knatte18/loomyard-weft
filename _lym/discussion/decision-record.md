## Goal

```markdown
## Aim

Rewrite the tests of `internal/loomcli` the way 42172d7c2 rewrote `internal/fabricengine`: replace the narrow tests with a few broad flow tests that each build one fixture and walk a whole flow through it, asserting at each step.

## Why

`lym gate report` (2026-12-19) puts this package among the costliest in the gate: about 9543 git calls and 69 CPU seconds per tier run. Git process starts from per-test fixtures are the cost, as `docs/research/test-git-call-sources.md` found. The fabricengine rewrite is the one gate-speed change that cut a package by a large factor.

## Done when

- Every behaviour the old tests asserted is asserted by a flow test, or the change description names why it is dropped.
- The package's git calls per tier run, as `lym gate report` gives them, fall by at least half.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity BLOCKING, open in rounds 1)
  - after-figures-not-from-reviewed-tree (class consistency, severity MEDIUM, open in rounds 1)
  - dropped-start-over-existing-status (class design, severity MEDIUM, open in rounds 1)
  - finalize-merge-onto-owed-tip-unasserted (class scope, severity MEDIUM, open in rounds 1)
  - git-call-halving-bar-unmet (class decision, severity BLOCKING, open in rounds 1)
  - unrun-tier2-tests-not-named (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-8b095c -->
- Ruled by parent on 2026-12-19, on finding F1: Accept the 8-13% git-call cut with real-hub landing coverage kept in place of the halving; the rest is landing code's own git, which the follow-up note cuts in production.
  Follow-up work outside the run, filed as the board note boardengine-git-calls-rest.
<!-- /lym:ruling parent-8b095c -->
