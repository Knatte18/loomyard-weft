# Make the farm-only test failures pass on the farm

Five tests failed when run on the farm (Septim) and passed on a local run.
Four came from a difference between the farm's run environment and a local one.
The fifth, `gaterun` `TestRunAttempt/CallerCancelEndsTheAttempt`, came from a cancel race in production code that loaded runs hit.
This change fixes the farm's environment where it differed, the tests where they assumed the local one, and the race.

## Changes

- **farmserve leaves `GOTMPDIR` unset.**
  A Go farm run set `GOTMPDIR` to the run's temp directory.
  Go 1.26's `t.TempDir` reads `GOTMPDIR` before `TMPDIR`,
  so a test that points `TMPDIR` at a directory of its own found its temp directories outside it.
  That broke `gitkit` `TestRunDirectory_HoldsEveryTempFileAndIsGoneAfterTheRun`
  and `tmuxkit` `TestSetEnv/temp_directory_lands_under_TMPDIR`.
  `TMPDIR` already names the run's temp directory, and the go command's own temp files follow it.
  A local run sets no `GOTMPDIR` either.
  A `GOTMPDIR` the caller sends is removed, so it cannot point the run's temp files outside the run.
  `doc.go` states the new settings.
- **The memory-cap tests hold their children above a Go child's mapped data.**
  The farm has no systemd user manager, so `proc.RunMemoryCapped` caps the data segment with `RLIMIT_DATA`.
  That limit counts every private writable mapping, each thread's reserved 8 MB pthread stack included.
  On the farm a cgo-linked test binary holding 16 MB mapped 162 MB of data (24 MB resident) with 9 threads at `GOMAXPROCS` 16.
  Under the tests' 128 MB cap that child died at start with `fatal error: runtime: cannot allocate memory`,
  which is the `proc` `TestRunMemoryCapped` failure.
  `testcover`'s `TestRunAlone/MemoryCapped` row runs a hoarding stand-in that is meant to be ended by the cap.
  It died at `runtime/cgo: pthread_create failed` instead, a line the out-of-memory classifier does not match.
  The cap in `proc`'s and `testcover`'s tests rises to 256 MB, still below the 384 MB the over-cap children keep,
  and their children run with `GOMAXPROCS=2`, so the thread stacks do not grow with the host's CPU count.
  At 256 MB the stand-in fails with `fatal error: runtime: out of memory`, which the classifier matches.
  The 16 MB within-cap child sits below the cap in both tests.
  A failing `TestRunMemoryCapped` row now reports the child's stderr.
  Production is unaffected: `testcover`'s memory limit is set only by the local `testtiming` tool,
  and gate tier caps are far above a Go program's baseline.
- **gaterun: a cancel that comes before the tied handle exists kills the child's process group.**
  `RunTiedChild`'s cancel killed the shell alone when it raced the return of `proc.StartTied`.
  A process the shell had started then held the output pipe for the whole 10 s wait delay,
  so it could outlive the attempt's return.
  A loaded farm run of `TestRunAttempt/CallerCancelEndsTheAttempt` failed that way:
  the row took 10.07 s and left one process carrying the row's marker.
  The child leads its own process group from its start, so the cancel now kills that group.
  Where there is no process group, as on Windows, the child alone is killed as before.
  A group kill that fails or kills nothing is logged.
  The race needs load: 40 runs of the row on an idle farm all passed before the fix.

## Test results on the farm

Whole runs on Septim, before (base `f683b4ebb`) and after.
The after runs were taken before the last review fixes to `farmserve`, `gaterun`, `proc` and `testcover` comments and logging,
so they are not runs of the final head.
The tier2 run names every package holding tier2 tests.

| Run | Before: failed | After: failed |
| --- | --- | --- |
| tier0, all packages | 2 (tmuxkit `TestSetEnv`, its subtest) | 2 (same) |
| tier1, all packages | 8 (gitkit rundir; proc `TestRunMemoryCapped` within-cap rows; testcover `TestRunAlone/MemoryCapped`; tmuxkit `TestSetEnv`) | 3 (gitkit rundir; tmuxkit `TestSetEnv`) |
| tier2, its packages | 4 (tmuxkit `TestSetEnv`; testcover `TestRunAlone/MemoryCapped`) | 2 (tmuxkit `TestSetEnv`) |

The two temp-directory tests still fail in the after runs because the farm runs the `lymfarm` installed beside the hub's `lym`,
which was still the base build.
They are expected to pass once the farm runs this build.
The in-tree evidence is that, on the farm, the tests that run a server built from this tree pass:
`TestRunSettings/GoCachesLieInTheRamRootAndTempDirectoriesFollowTMPDIR`
and `TestRunnerMode/ACommandGetsTheRunsEnvironmentOverTheSentOne` assert that a run's environment holds no `GOTMPDIR`.
`proc` `TestRunMemoryCapped` and `testcover` `TestRunAlone/MemoryCapped` no longer fail in the after tier1 and tier2 runs.
`TestRunAttempt/CallerCancelEndsTheAttempt` passed in both whole tier1 runs, as the race needs load to show.

A local tier0 run of all packages had 0 failures and 960 skips, the same skip count as the farm's tier0 runs.
A local tier1 run of `proc`, `testcover` and `gaterun` on this branch passed all 232 tests, the capped rows included.

## Skips on the farm that a local run does not have

Each one names its cause; none passes silently.

- 22 tests (16 in tier1, 6 in tier2): "this host has no systemd user manager that caps a scope's memory".
  The farm runs no user manager, so a scope's memory cap cannot be tested there.
- 10 tests (4 in tier1, 6 in tier2): "dotnet is not on PATH".
  Installing .NET on the farm is separate work.
- 1 test: "the test user has no group besides its own to hand a file to".
- 4 tests (3 in tier1, 1 in tier2) skip inside a farm run, each naming the farm run's own process cap, namespaces and read-only mounts,
  or module settings and offline sandbox, as what stands between the test and what it checks.

## Design decisions

- The memory-cap tests change rather than the cap: `RLIMIT_DATA` is the only per-process cap without a user manager.
  Its count of reserved thread stacks matters only for caps near a Go program's baseline, which only these tests set.
- No hook reaches the window between the child's start and the handle store.
  A test could enter it only through a function in the production file that only tests call,
  so `TestRunAttempt/CallerCancelEndsTheAttempt` stays the only test reaching it, and only under load.
- Local whole runs were limited to tier0, because the local machine was overloaded.
  Each farm failure was compared by a local run of its package instead.

## To check by hand

- Run tier0, tier1 and tier2 whole with `--host farm` once the farm runs this build, and confirm that none of the five tests above fails.
  The after runs above predate the last review fixes and ran the base `lymfarm`.
- A `farm: false` setting that keeps tier 2 off the farm can be removed once those runs pass.

## Merge danger

**Door:** two-way
**Blast radius:** gate
