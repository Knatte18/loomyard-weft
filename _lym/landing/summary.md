# Discount a budget re-run on a loaded host; rerun a crashed shared build

`lym gate test` changes in two ways.
A package time budget finding is dropped when other work loaded the host around the confirming re-run.
A shared build that crashes on this machine now gets one rerun.

Closes #421
Closes #423

## Package time budget under host load

A Go test package that the change touches and that goes over its time budget runs once more alone,
and a time still over the budget fails the call.
This failed calls in which every test passed, apparently because of host load.
In one, `internal/gatecli` took 117.1s and then 205.1s in its re-run on the same host, against a budget of 110s.
The load was not measured in that case.

A re-run on this machine now reads how busy the host's CPUs are, from `/proc/stat` over a one-second window
(`internal/gatecli/hostload.go`).
It reads just after the re-run, and also just before it when the first run was on this machine.
`budgetRerun` takes the larger share, and `judgeBudget` judges it.
At half or more of the CPU time busy (`loadedHostBusyShare`), a re-run time over the budget is no finding.
It becomes a `rerun-loaded` budget notice that names both times and the busy share,
and `gateslot.BudgetNotice` gains `host_busy_share`.
The run's pass is not carried, so a later call measures the package again.

A re-run on the farm is judged as before.
Where `/proc/stat` cannot be read, as off Linux, the share reads 0 and nothing changes.

`internal/gatecli` is within its budget on an idle host, so its tests are not cut.
`lym gate test --host local --tier 1 ./internal/gatecli -- -count=1`, run on this branch with 12 CPUs
that were 6% busy just before and 2% just after, passed in 44.6s wall time,
within both the 60s default and the package's 110s exemption.

## Rerun a crashed shared build

A shared build that exited with 128 plus a crash signal's number, such as an Internal CLR error's SIGABRT (exit 134),
blocked every tier that opts into the build.
Such an exit judges no code under test, so every hub now reruns a crashed build on this machine once, as it does a crashed tier run.
The farm's shared build gets no rerun.

The first run's record names the signal in `runner_crash`.
The rerun starts after the call's rerun delay, its record is marked `rerun`, and its result is the build's.
If the rerun's shell cannot start, stderr says so and the crash stands.
An ordinary failure, a timeout or a cancelled call gets no rerun.

The build's exit code now goes through `gaterun.TierExitCode`,
so a shell that dies of a crash signal reads as 128 plus that signal instead of 1.

## Design decisions

- The load is read outside the re-run, since a read during it would count the package's own processes,
  and a package that loads the CPUs itself would excuse its own slowness.
  The cost is about a second of wall time per read.
  Load that starts and ends inside the re-run goes unseen.
- A loaded re-run gives a notice rather than a scaled budget, so times are reported as measured.
- The first run's load is not judged.
  A re-run that was stopped or killed judges no time, so the first time still stands and can fail the call.

## Not exercised

The budget tests inject the busy shares, and `TestHostBusyShare` covers the parsing of `/proc/stat` text.
No test added here puts real load on a host to see a finding become a notice.
Gate calls made through the integration tests' gate helper read no host load.

## Merge danger

**Door:** one-way
**Blast radius:** gate

Run records can now hold the `rerun-loaded` notice kind and `host_busy_share`,
and a revert does not remove them from records already written.
