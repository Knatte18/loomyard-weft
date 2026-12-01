## Goal

```markdown
## Seen (2026-12-01)

The fabric restructure's record (D6) asked the engine's real-repository tests to collapse to one `tier1` test per action kind and one seam test per flow shape, with a 50% cut in fabric's `tier1` time (D10).
That was not built: each part kept engine scenario tests for "the rule each alone guards", and the core's rule tests were added beside them.
`internal/fabricengine` still holds 499 tests, 377 of them building hubs through hubforge or gitkit (2 205 builder calls, 261 of them `hubforge.CopyHub`).
`internal/fabriccore` has 83 tests with about 1 450 table rows and no git.
`docs/research/speed/fabric-core-remeasure-2026-12-01.md` measured fixture git processes down 16% and fabric `tier1` time down 35%, short of the half.

## Operator decision (2026-12-01)

Fabric is to be cut: its run time, its tests above all, must come down.

## Idea

Delete every engine scenario test whose rule a `fabriccore` row now covers, keeping about one real-repository test per action kind and one per flow shape, as D6 asked.
Then cap hubforge and gitkit builder calls in `internal/fabricengine` with a test, so new engine tests do not regrow the suite.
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
  - doc-and-cap-header-claim-shape-tree-lacks (class consistency, severity MEDIUM, open in rounds 1)
  - one-test-per-action-kind-goal-not-reached (class decision, severity MEDIUM, open in rounds 1)
  - pattern-single-repo-hub-names-deleted-test (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
