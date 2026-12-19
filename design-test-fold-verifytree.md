# Fold verifytree tests into a few broad flows that build fixtures once

`test-fold-verifytree` · Task · enhancement, testkit · draft

Depends on: [`stale-branch-baseline-halt`](design-stale-branch-baseline-halt.md)

## Why

`docs/benchmarks/test-package-cost-ranking.md` ranks `internal/verifytree` among the costliest Go test packages by processes and git calls its tests start.
The pilot test-fold-ideengine cut `internal/ideengine` from 1073 to 597 processes and git calls by folding per-subtest hub, pair and repository builds into a few ordered flows that build each once.
This task does the same for this package.

## Scope

- In `internal/verifytree`, find the tests that build a hub, pair, repository or worktree per test or subtest, and fold them into a few ordered flows that build each once and check many outcomes on it.
- Reuse one fixture across steps where a step resets only the state it asserts on; a failed step ends its flow.
- Keep every rule the deleted tests checked, as a row of a kept table or a step of a kept flow.
- Change no production code beyond what a shared fixture needs.
- If the package starts few setups per test and a fold sheds little, say so in the change description and land only what clearly cuts cost.

## Measure

State the package's processes, git calls and top-level tests before and after in the change description, from the gate's cost figures, measured on the same host.
The aim is a clear drop in processes and git calls, not in lines.
