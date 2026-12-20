## Goal

```markdown
## Why

`docs/benchmarks/test-package-cost-ranking.md` ranks `internal/shedcli` among the costliest Go test packages by processes and git calls its tests start.
The pilot test-fold-ideengine cut `internal/ideengine` from 1073 to 597 processes and git calls by folding per-subtest hub, pair and repository builds into a few ordered flows that build each once.
This task does the same for this package.

## Scope

- In `internal/shedcli`, find the tests that build a hub, pair, repository or worktree per test or subtest, and fold them into a few ordered flows that build each once and check many outcomes on it.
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

### Added after Discussion (parent, 2026-12-20): Repeat the after measurement once after a farm build fault

Decision: Repeat the one tier2 farm measurement call once. A call that starts no test binary because the farm's build of a dependency failed produced no figure and does not count as the one call. If the repeat also fails the same way, land with the after figures named unmeasured and the failure log cited.

Rationale: The failure is a truncated cgo file in a third-party package the diff never touches, a farm build-cache fault rather than a measurement; the Measure rule is about one figure, not one attempt at one.

### Added after Discussion (parent, 2026-12-20): One more after call on the fixed tip

Decision: Allow one more lym gate test --tier tier2 --host farm ./internal/shedcli on the fixed tip as the after figure. A measurement call counts only once it runs on a tree whose tests pass; no further calls after this one.

Rationale: The repeat ran on a tree with a fold fault, so its figures are not an after figure; one green call on the tip is what the Measure section asks for.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
