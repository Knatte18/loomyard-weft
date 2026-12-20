## Goal

```markdown
## Why

`docs/benchmarks/test-package-cost-ranking.md` ranks `internal/tenting` among the costliest Go test packages by processes and git calls its tests start.
The pilot test-fold-ideengine cut `internal/ideengine` from 1073 to 597 processes and git calls by folding per-subtest hub, pair and repository builds into a few ordered flows that build each once.
This task does the same for this package.

## Scope

- In `internal/tenting`, find the tests that build a hub, pair, repository or worktree per test or subtest, and fold them into a few ordered flows that build each once and check many outcomes on it.
- Reuse one fixture across steps where a step resets only the state it asserts on; a failed step ends its flow.
- Keep every rule the deleted tests checked, as a row of a kept table or a step of a kept flow.
- Change no production code beyond what a shared fixture needs.
- If the package starts few setups per test and a fold sheds little, say so in the change description and land only what clearly cuts cost.

## Measure

State the package's processes, git calls and top-level tests before and after in the change description. Before is the package's tier2 baseline in `lym gate report` package_costs on the farm; after is one call, `lym gate test --tier tier2 --host farm <package>`, on the branch tip. No base checkout and no call on this machine.
The aim is a clear drop in processes and git calls, not in lines.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - pattern-held-by-names-deleted-test (class consistency, severity MEDIUM, open in rounds 1)
  - summary-after-figures-not-from-measure-call (class consistency, severity MEDIUM, open in rounds 1)
  - summary-baseline-skip-claim-host-unproven (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
