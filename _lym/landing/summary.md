# Run internal/loomcli's serial smoke tests in parallel

`internal/loomcli` sets the wall time of the whole tmux-tier run.
Most of its time went to a serial phase:
the Go test runner runs every top-level test that does not call `t.Parallel` one at a time, before any parallel test starts.
This change makes the slow serial tests parallel, which removes nearly all of that phase.

## Measurements

One tmux-tier run of `internal/loomcli` before the change and one after, both with `-count=1` and the tier's settings (`-p=4 -parallel=12`, `GOMAXPROCS=4`).
Each figure comes from a single run on a machine shared with other work, so it carries that run's noise.

| | Before | After |
|---|---|---|
| Wall time of the tier run | 99.4 s | 67.8 s |
| Package time, from `go test`'s `ok` line | 92.7 s | 55.8 s |
| Summed time of the top-level tests that ran serially | 46.8 s | 4.0 s |
| Slowest top-level test | 17.3 s | 14.6 s |

The serial tail before the change was the tmux-tier smoke tests, between 1.4 s and 7.0 s each.
The largest were `TestSmokeRunStandalone` (7.0 s), `TestSmokeStepBootstrapWiring` (6.3 s), `TestSmokeBootstrapLifecycle` (5.4 s) and `TestSmokeGate_RepromptsThroughARealPaneAndFixesTheArtifact` (5.2 s).
After the change the slowest smoke tests take longer each (11.8 s and 11.5 s), since they now share the machine with the other tests;
the package still finishes 37 s sooner.

## What changes

- The serial top-level tests in these files now call `t.Parallel`:
  `smoke_test.go`, `smoke_bootstrapwiring_test.go`, `smoke_gate_test.go`, `smoke_driverstrand_test.go`,
  `smoke_attachprobe_test.go`, `smoke_starttail_test.go`, `smoke_resumearming_test.go` and `integration_driverbootstrap_test.go`.
  So does the repository-scan guard `TestDriverChoiceSingleSiteInvariant_OnlyLoomcliReadsTheSeedDriverField`, which only reads files.
- `TestSmokeStart_NeverAttachesAndAddsNoOperatorStrand` set `TMUX` with `t.Setenv`, which rules out `t.Parallel`.
  It now passes `TMUX` to the one `lym loom start` subprocess that needs it, through the extra-environment argument the other smoke calls already use.
  `os/exec` keeps the last value of a repeated key, so the passed value overrides any inherited `TMUX`.

## Design decisions

- **Why these tests can run in parallel.**
  Each test copies a hub into its own temp directory.
  The fixtures find their processes by that test's own worktree, hub path or temp directory,
  and each hub's tmux server runs on that hub's own socket key.
  No test in the set changes the environment, the working directory or a package variable,
  and no production file of `internal/loomcli` calls `os.Setenv` or `os.Chdir`.
  `TestSmokeStatusStrandAcrossDriverSeeds` already ran in parallel on the same fixtures.
- **Steps within a test stay in order.**
  The subtests of `TestSmokeRunStandalone`, `TestSmokeBootstrapLifecycle` and `TestSmokeStepBootstrapWiring` build on the state the step before left, so they stay sequential.
- **What stays serial.**
  `TestLoomVerbs_StaleStampReconcilesBeforeACirclingVerbLoads` sets `cobra.EnableTraverseRunHooks`, a process global, and keeps its comment saying so.
  The tests that call `t.Setenv` stay serial too.
  The remaining serial tests sum to 4.0 s, so cutting their git spawns would gain little.
- **No package split.**
  With the serial phase down to 4.0 s, the package's time is the time of its parallel phase,
  and the earlier fabricengine sharding study found that splitting a package into processes does not cut that.

## To check by hand

- The smoke tests now start more tmux servers, detached drivers and `lym` subprocesses at once.
  Watch for flakiness on a loaded machine, in particular in `TestSmokeBootstrapLifecycle`'s concurrent-bootstrap step, which samples driver pids every 2 ms.

## Merge danger

**Door:** two-way
**Blast radius:** tests
