# Stop false CPU cost findings on a farm held to fewer CPUs

When Windows holds WSL to some of its CPUs, Linux still counts them all.
Tests then spread over more CPUs than they get, and cost far more CPU seconds with the same processes and git calls.
Measured on one farm, a run cost 750 to 770 CPU seconds with no limit and 1596 to 1776 with the limit in Windows alone.
With Linux held to the same number of CPUs it cost 639 to 664.
Such runs failed for rising past their CPU baseline although the change under test was not at fault.

## What changes

- **Gaming mode holds Linux too.**
  While gaming mode limits the CPUs, the farm's Windows script also sets `AllowedCPUs` on the farm user's systemd slice to as many CPUs.
  It lifts the hold when gaming mode ends.
  This is the one command the script runs as root in the distribution on its own; the farm docs say so.
- **Callers size runs by the CPUs the farm has now.**
  Each lease answer names the CPUs the farm's runs may use, read as the lease is granted.
  `{parallel}` and `GOMAXPROCS` follow that number, unless `gate.farm.tier_parallel` sets another.
  Each run result names the fewest CPUs the run had.
- **CPU seconds are compared only like with like.**
  A CPU baseline now records how many CPUs the farm had, in `cpu_counts`.
  A run with another number of CPUs, or on a farm held to fewer than its kernel counts, has no CPU time judged.
  A held farm sets no CPU baseline, but still lowers the counts.
- **A timed-out run on a slow farm reports its timeout.**
  The farm server ended a runner at a bound counted from the runner's start,
  while the commands' own timeout counts from theirs, so a slow start could leave the run with no result.
  A runner now has 30 seconds more to start.
  This is the likely cause of the one failure of `the farm's timeout flag gives the tier timeout line`,
  read from the code; the failure was not reproduced.

## Design decisions

- A farm in WSL can never see a limit that Windows sets by other means, such as a Process Lasso rule.
  There, and where the farm or the baseline names no CPUs, a CPU rise fails a run only beside a rise of the processes, git calls or tmux servers.
  Alone it passes with a notice.
  So a change that costs a WSL farm only CPU time no longer fails a run there; a run on the caller's own machine still judges it.
- Sleep seconds do not count as such a rise, since a machine short of CPUs raises them too.
- When a farm's number of CPUs changes for good, its next landed measurement replaces the CPU baseline, higher or lower.
- The new message and record fields are optional, so an older caller or farm works with a newer one, and the protocol version stays.

## To do and check by hand

- Run the farm's Windows setup script again on each WSL farm: its revision is now 8, and the installed script lacks the hold until then.
- The PowerShell and systemd steps of the hold have not been run on a Windows machine.
  Turn gaming mode on with CPUs set, and check that `nproc` as the farm user shows that number, and every CPU again once it ends.
- A CPU baseline measured under a limit before this change stays too high until a lower measurement replaces it.
- The changed code is compiled and vetted, but its new and changed tests had not been run when this was written.

## Merge danger

**Door:** one-way
**Blast radius:** farm
