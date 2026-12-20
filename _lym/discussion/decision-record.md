## Goal

```markdown
## Why

`docs/benchmarks/test-package-cost-ranking.md` ranks `internal/preflight` among the costliest Go test packages by processes and git calls its tests start.
The pilot test-fold-ideengine cut `internal/ideengine` from 1073 to 597 processes and git calls by folding per-subtest hub, pair and repository builds into a few ordered flows that build each once.
This task does the same for this package.

## Scope

- In `internal/preflight`, find the tests that build a hub, pair, repository or worktree per test or subtest, and fold them into a few ordered flows that build each once and check many outcomes on it.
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

### Added after Discussion (answerer, 2026-12-20): One repeat of the after measurement on the fixed branch tip

Decision: Yes: make one more call, `lym gate test --tier tier2 --host farm ./internal/preflight`, on the new branch tip (259cb1bb1), and take the after figures from it; this replaces the failed call as the after measurement. No base checkout and no call on this machine. If this call also fails, or does not run on farm, report to your parent instead of calling again. State in the change description that the first after call failed on a fixture path clash and was repeated.

Rationale: The entry's Measure section asks for the package's processes, git calls and top-level tests after the change, on the branch tip. The one call it lists stopped at a failed step, so its figures do not cover the package, and it ran on a commit that is no longer the tip. One repeat of the same command is what gives the figures the entry asks for, and it confirms the fold passes. It rests on: Decision record, Goal, Measure: 'State the package's processes, git calls and top-level tests before and after in the change description.' and 'after is one call, `lym gate test --tier tier2 --host farm <package>`, on the branch tip. No base checkout and no call on this machine.' The board entry's body has the same Measure section. The `--host farm` value also matches `lym gate timed-host-rule`.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - failure-row-restore-not-verified (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-50385c -->
- Ruled by arbiter on 2026-12-20, on finding F1, at round 1 at Code-Bouncer of run test-fold-preflight: Accept the gap. Each failure row's restore stays unchecked, because every restore is traced complete and fails its step on any I/O error, and the Reconcile step's closing OK assertion catches leftover drift. A check after each restore would cut the measured drop and need a farm call the decision record does not allow.
<!-- /lym:ruling arbiter-r1-50385c -->
