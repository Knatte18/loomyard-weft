## Goal

```markdown
## Why

`docs/benchmarks/test-package-cost-ranking.md` ranks `internal/machinecli` among the costliest Go test packages by processes and git calls its tests start.
The pilot test-fold-ideengine cut `internal/ideengine` from 1073 to 597 processes and git calls by folding per-subtest hub, pair and repository builds into a few ordered flows that build each once.
This task does the same for this package.

## Scope

- In `internal/machinecli`, find the tests that build a hub, pair, repository or worktree per test or subtest, and fold them into a few ordered flows that build each once and check many outcomes on it.
- Reuse one fixture across steps where a step resets only the state it asserts on; a failed step ends its flow.
- Keep every rule the deleted tests checked, as a row of a kept table or a step of a kept flow.
- Change no production code beyond what a shared fixture needs.
- If the package starts few setups per test and a fold sheds little, say so in the change description and land only what clearly cuts cost.

## Measure

State the package's processes, git calls and top-level tests before and after in the change description, from the gate's cost figures, measured on the same host.
The aim is a clear drop in processes and git calls, not in lines.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Before from the farm baseline, after from one farm call

Decision: Take the before figures from lym gate report package_costs, the tier2 baseline of internal/machinecli on septim (870 processes, 870 git calls). Take the after figures from one call, lym gate test --tier tier2 --host farm ./internal/machinecli, on the branch tip. No base checkout and no call on this host. A failed call is fixed and reported before any second call.

Rationale: Process and git call counts do not depend on the host, and the farm baseline is the measured before on septim; a base checkout and local calls cost Neve for nothing.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - rename-step-origin-only-beam-lost (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
