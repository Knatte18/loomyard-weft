# Decisions from the Go test package cost ranking

`test-cut-rank-by-cost-decisions` · Note · feature

Depends on: [`test-cut-rank-by-cost`](design-test-cut-rank-by-cost.md)

The ranking of Go test packages by gate cost is at `docs/benchmarks/test-package-cost-ranking.md`.

Findings that ask for a decision:

- Pilot: `internal/ideengine` (1073 processes, all git, from 35 hub and pair setup sites over 11 top-level tests). File its tapestry task in project test-cut, folding `TestFabricVerbsRegenerateHubWorkspace`, `TestRegenerateHubWorkspace_WritesTheBuiltFiles`, `TestCloneReset_CountsTheEditorFilesAsLyms`, `TestMenuScenario` and the per-step pairs of `TestSpawnScenario` and `TestSpawnAnchoredScenario` into a few flows over shared hubs.
- `internal/hubforge` ranks first (1942 processes) but was not taken as pilot: its tests check the hub builder every other package's fixtures rest on. Decide whether it joins the further wave or stays out.
- `internal/shellguard` and `internal/testkit/tmuxrec` spawn shells and tmux servers, not git, and `tools/machinecost`, `internal/unusedimports` and `internal/lymcwd` spend CPU in process: a hub fold sheds little there. Decide whether the further wave leaves them out.
- The ranking leaves out every package the wave-one test-cut tasks touch, since none had landed; their costs need a fresh read after they land.
