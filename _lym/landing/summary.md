# Run internal/loomcli's serial tests in parallel

`internal/loomcli` set the wall time of the whole tmux-tier test run:
`docs/research/gate/septim-gate-bench.md` (2026-11-29) has it at 57 s of that run's 58 s.
Much of the package's time went to a serial phase:
the Go test runner runs the top-level tests that do not call `t.Parallel` one at a time, before the parallel ones proceed.
This change marks the slow serial smoke tests and the package's offline tests parallel.
Only test files change.

## Measurements

One tmux-tier run of `internal/loomcli` before the change and one after, both with `-count=1` and the tier's settings (`-p=4 -parallel=12`, `GOMAXPROCS=4`).
Each figure comes from a single run on a machine shared with other work, so it carries that run's noise.
Both runs tested `internal/loomcli` alone, not the whole tmux-tier run.
The "After" run included the parallel repository-scan guard named below, and was made before the other offline tests were marked parallel.

| | Before | After |
|---|---|---|
| Wall time of the single-package run, `go vet` included | 99.4 s | 67.8 s |
| Package time, from `go test`'s `ok` line | 92.7 s | 55.8 s |
| Summed time of the top-level tests that ran serially | 46.8 s | 4.0 s |
| Slowest top-level test | 17.3 s | 14.6 s |

The serial tail before the change was mostly the tmux-tier tests this change marks parallel.
The largest were `TestSmokeRunStandalone` (7.0 s), `TestSmokeStepBootstrapWiring` (6.3 s),
`TestSmokeBootstrapLifecycle` (5.4 s) and `TestSmokeGate_RepromptsThroughARealPaneAndFixesTheArtifact` (5.2 s).
After the change the slowest smoke tests take longer each (11.8 s and 11.5 s), since they share the machine with the other tests.

## What changes

- Twelve tmux-tier tests that ran serially now call `t.Parallel`, in these files:
  `smoke_test.go`, `smoke_bootstrapwiring_test.go`, `smoke_gate_test.go`, `smoke_driverstrand_test.go`,
  `smoke_attachprobe_test.go`, `smoke_starttail_test.go`, `smoke_resumearming_test.go`
  and `integration_driverbootstrap_test.go`.
- The offline tests that ran serially and touch no process-wide state now call `t.Parallel` too,
  among them the repository-scan guard `TestDriverChoiceSingleSiteInvariant_OnlyLoomcliReadsTheSeedDriverField`.
- `TestSmokeStart_NeverAttachesAndAddsNoOperatorStrand` set `TMUX` with `t.Setenv`, which rules out `t.Parallel`.
  It now passes `TMUX` to the one `lym loom start` subprocess that needs it, as extra environment.
  `os/exec` keeps the last value of a repeated key, so the passed value overrides an inherited `TMUX`.

## Design decisions

- **Why the tmux-tier tests can run in parallel.**
  Each test copies a hub into its own temp directory.
  The fixtures find their processes by that test's own worktree, hub path or temp directory,
  and each hub's tmux server runs on that hub's own socket key.
  None of these tests changes the environment, the working directory or a package variable,
  and `internal/loomcli` calls neither `os.Setenv` nor `os.Chdir`.
- **Steps within a test stay in order.**
  The subtests of `TestSmokeRunStandalone`, `TestSmokeBootstrapLifecycle` and `TestSmokeStepBootstrapWiring`
  build on the state the step before left, so they stay sequential.
- **What stays serial.**
  Tests that change process-wide state:
  those that call `t.Setenv`, directly or through a fixture helper,
  those that capture log output with `logcapture`, which swaps the process-global logger,
  and `TestLoomVerbs_StaleStampReconcilesBeforeACirclingVerbLoads`, which sets `cobra.EnableTraverseRunHooks`.
- **No git spawns cut and no package split.**
  The serial tests summed to 4.0 s in the "After" run, so cutting their git spawns would gain little.
  A package split was to follow only if a measurement showed that it cuts the wall time,
  and no split of `internal/loomcli` was measured.
  `docs/research/speed/fabricengine-shards-2026-11-09/report.md` found that
  running `internal/fabricengine`'s tests as several shard processes did not cut that package's wall time on a loaded machine.

## To check by hand

- The smoke tests now start more tmux servers, detached drivers and `lym` subprocesses at once.
  Watch for flakiness on a loaded machine,
  in particular in `TestSmokeBootstrapLifecycle`'s concurrent-bootstrap step, which samples driver pids every 2 ms.

## Merge danger

**Door:** two-way
**Blast radius:** tests
