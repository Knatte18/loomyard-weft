## Goal

```markdown
## Why

`docs/benchmarks/test-package-cost-ranking.md` ranks `tools/forkaudit` among the costliest Go test packages by processes and git calls its tests start.
The pilot test-fold-ideengine cut `internal/ideengine` from 1073 to 597 processes and git calls by folding per-subtest hub, pair and repository builds into a few ordered flows that build each once.
This task does the same for this package.

## Scope

- In `tools/forkaudit`, find the tests that build a hub, pair, repository or worktree per test or subtest, and fold them into a few ordered flows that build each once and check many outcomes on it.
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

### Added after Discussion (parent, 2026-12-20): One more after call on the fixed tip

Decision: Make one more call, lym gate test --tier tier2 --host farm ./tools/forkaudit, on tip e7f0057c3 and report its figures as the after measure. No further calls.

Rationale: The earlier after call failed on a test-count budget finding, and the tip has changed since, so its figure no longer measures the branch tip the record names.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - summary-after-figures-not-tied-to-named-tier2-call (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-d7015e -->
- Ruled by arbiter on 2026-12-20, on finding F1, at round 1 at Code-Bouncer of run test-fold-forkaudit: Finding is wrong: package_costs tier 2 latest for tools/forkaudit is 174 processes / 138 git calls, measured 2026-12-20T09:02:57 on septim, the tier2 call 1797753775128515245-524764 on tip e7f0057c3 the record names (317/268 is the tier 2 baseline); the summary's after figures stand unchanged.
<!-- /lym:ruling arbiter-r1-d7015e -->
