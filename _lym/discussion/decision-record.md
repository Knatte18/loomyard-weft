## Goal

```markdown
## Why

`docs/benchmarks/test-package-cost-ranking.md` ranks `internal/ideengine` as the pilot of the second test-cut wave:
1073 processes, all git, from 35 setup sites across 11 top-level tests, with test code about four times its production code.
The first wave cut test count but not processes; this pilot must cut processes and git calls.

## Scope

- Fold `TestFabricVerbsRegenerateHubWorkspace`, `TestRegenerateHubWorkspace_WritesTheBuiltFiles`, `TestCloneReset_CountsTheEditorFilesAsLyms` and `TestMenuScenario`,
  which build hubs or repositories per subtest, into a few broad flows that build each hub once and check many outcomes on it.
- Fold the per-step pairs of `TestSpawnScenario` and `TestSpawnAnchoredScenario` the same way.
- Keep every rule the deleted tests checked, as a row of a kept table or a step of a kept flow.
- Lower the package's cost baseline to what the folded tests start.

## Measure

State the package's processes, git calls and top-level tests before and after in the change description,
from the gate's cost figures.
The aim is a clear drop in processes and git calls, not in lines.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): One more tier2 run for the after figures

Decision: After the fix in b519421ae, run lym gate test --tier tier2 --host farm ./internal/ideengine once more, with the same host as the before figures, and take the after figures from lym gate report tier2 latest. A further failure is fixed and reported, not rerun without asking.

Rationale: The failed run ended the Spawn scenario early, so its cost figures are no after figure; the pilot's whole point is that comparison.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
