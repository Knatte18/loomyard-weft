# Discount a budget re-run on a loaded host; rerun a crashed shared build

`lym gate test` changes in two ways.
A package time budget no longer fails because other work loaded the host.
A shared build that crashes now gets one rerun.

## Package time budget under host load

If a Go test package that the change touches goes over its time budget, it runs once more alone, and a time still over the budget fails the call.
The run that prompted this change failed on that check alone.
`internal/gatecli` took 117.1s in the first run and 205.1s in its re-run, on the same host.
Its budget is 110s, and every test passed.
The re-run measured the other gate runs on the host more than the package.

Now a re-run on this machine reads how busy the host's CPUs are (`internal/gatecli/hostload.go`).
It reads the CPU line of `/proc/stat` over a one-second window just before the re-run and again just after it.
During those windows the call runs nothing of its own, so the busy share is other work.
`judgeBudget` takes the larger of the two shares.
If other work kept at least half the CPU time busy (`loadedHostBusyShare`), a re-run time over the budget is not a finding.
It becomes a `rerun-loaded` budget notice instead.
The notice names both times and the busy share, and `gateslot.BudgetNotice` gains `host_busy_share`.
As with a farm re-run that could not run, the run's pass is not carried, so a later call measures the package again.

A re-run on the farm is judged as before, since this machine's load says nothing about the farm.
Where `/proc/stat` cannot be read, as off Linux, the share reads 0 and the check behaves as before.
`pattern/PATTERN-test-speed.md` and the package doc say the same.

On an idle host, `internal/gatecli` is within its budget, so its tests are not cut.
Measured on this branch with `lym gate test --host local --tier 1 ./internal/gatecli -- -count=1`:

- The host's CPUs were 6% busy in the second before the run and 2% in the second after it.
  The load average was 2.75 before and 3.50 after, on 12 CPUs.
- The run passed in 44.6s wall: 1248 tests passed, 4 were skipped and none failed.
  There was no budget notice, so the package's summed test time was within the 60s default, never mind its 110s exemption.

## Rerun a crashed shared build

Before this change, `runBuild` ran the shared build once.
A build that exited with 128 plus a crash signal, such as an Internal CLR error ending in SIGABRT (exit 134), blocked every tier that opts into the build.
The crashed tier run itself already gets one rerun.

Decision: every hub reruns a crashed shared build.
The exit code shows the toolchain crashed, and that says nothing about the code under test.
The check reads only the exit code, so it holds for any language.

`runBuild` now splits into `attemptBuild`, `recordBuild` and `rerunCrashedBuild`.
After a crash, the first record names the signal in `runner_crash`.
The build then runs once more after the call's rerun delay.
That rerun's record is marked `rerun`, and its result is the build's.
A timeout, a memory-cap kill or a cancelled call gets no rerun.
The build's exit code now goes through `gaterun.TierExitCode`, as a tier command's does.
So a shell that dies directly of a crash signal reads as 128 plus that signal, not as 1.
`pattern/PATTERN-gate-slot.md`'s shared-build entry and the package doc say so.

## Tests

- `TestRunBuild` covers the build's runs; it was `TestRunBuildTimeout`, and the timeout rows are unchanged.
  New rows: a crashed build whose rerun passes lets its tier run, a build that crashes twice fails on the rerun's exit, and an ordinary failure runs once.
- `TestBudgetJudgment` gets these rows:
  - a re-run over the budget on a host other work kept busy passes, unconfirmed;
  - the same re-run on a host under half busy still fails;
  - a farm re-run fails whatever this machine's load.
- `TestHostBusyShare` covers how the CPU line of `/proc/stat` is read.

## Design decisions

- The load is read outside the re-run, not during it.
  A read during the re-run would count the package's own processes, so a package that loads the CPUs itself would excuse its own slowness.
  The cost is about two seconds of wall time per budget re-run.
  The bound is that load starting and ending inside the re-run goes unseen.
- A loaded re-run gives a notice, not a scaled budget.
  The time is reported as it was measured, and the pass is not carried, so a later call on a quieter host judges the package again.
- The first run's time is not probed: only a re-run over the budget, which is the measurement that fails a call, is discounted.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
