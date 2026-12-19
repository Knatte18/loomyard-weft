# Rank Go test packages by test cost and name a fold pilot

Adds `docs/benchmarks/test-package-cost-ranking.md`, a measurement report that ranks the Go test packages by what their tests cost,
so the next pass that folds narrow tests into a few broad flows starts where it sheds the most processes and git setups.
Folding by test count alone left cost unchanged: `internal/shuttleengine/codexengine` went from 63 to 48 top-level tests and started as many processes after as before.

The figures are the packages' recorded cost baselines for the test run that covers unit, integration and tmux tests together, as of commit `efe698cce`:
processes and git calls started, and least CPU seconds per host.
The report adds, per package, a static count of hub, pair and repository setup sites in its test files and its top-level test count.
Packages whose tests other changes in flight are rewriting are left out, as are four stale baselines of packages that moved.
No test ran to produce it.

Top ten, heaviest first by processes started:

| Rank | Package | Processes | Git calls | Setup sites | CPU s |
|---|---|---|---|---|---|
| 1 | `internal/hubforge` | 1942 | 1942 | 0 | 16.2 |
| 2 | `internal/ideengine` | 1073 | 1073 | 35 | 5.9 |
| 3 | `internal/hubreconcile` | 880 | 880 | 3 | 9.6 |
| 4 | `internal/machinecli` | 870 | 870 | 6 | 6.3 |
| 5 | `internal/cleanupcli` | 640 | 638 | 4 | 3.0 |
| 6 | `internal/shellguard` | 603 | 0 | 0 | 5.0 |
| 7 | `internal/testkit/tmuxrec` | 591 | 0 | 0 | 2.7 |
| 8 | `internal/adoptcli` | 587 | 587 | 14 | 3.9 |
| 9 | `internal/hubgeom` | 541 | 540 | 31 | 4.4 |
| 10 | `internal/viewcli` | 493 | 482 | 9 | 11.1 |

The pilot is `internal/ideengine`: 1073 processes, all git, from 35 setup sites across 11 top-level tests, with test code about four times its production code.
The tests to fold are `TestFabricVerbsRegenerateHubWorkspace`, `TestRegenerateHubWorkspace_WritesTheBuiltFiles`, `TestCloneReset_CountsTheEditorFilesAsLyms` and `TestMenuScenario`, each building hubs or repositories per subtest,
and the per-step pairs of `TestSpawnScenario` and `TestSpawnAnchoredScenario`.

## Design decisions

- `internal/hubforge` ranks first but is not the pilot: its tests check the hub builder that every other package's fixtures rest on.
  `internal/hubreconcile` is the next candidate.
- Setup sites are a static count of call sites, not of runs; the measured git calls carry the runtime figure.
- `internal/shellguard` and `internal/testkit/tmuxrec` spawn shells and tmux servers rather than git, so a hub fold sheds little there.

## Merge danger

**Door:** two-way
**Blast radius:** docs
