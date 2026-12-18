# The dobby spawns no pass for a run with nothing to do

`dobby-pass-wave-cpu` · Task · bug, dobby, batten · running · Code-Burler-Review

## Seen

On Neve on 2026-12-18, with about ten runs in flight, the dobby starts `lym batten run <slug> --continue-pass` for every run
about every 30 seconds (`passArgs` and `spawnPass` in `internal/beamcli/dobbydeps.go`).
Each pass starts `lym batten step <slug> --until-stop --loop-keeper=...` and a `--loop-detached` child,
so one wave is about 30 lym processes that start in the same second, each living 5 to 15 seconds
and spending 1 to 3 seconds of CPU.
`ps` sampled every 5 seconds showed a wave at 08:49:10 and another at 08:49:41.
That is roughly a minute of CPU per wave, about two cores held all the time, with a burst of 30 runnable processes each wave,
on a machine whose test work the farm mostly takes.

## Idea

A pass over a run whose state did not change since the last pass should cost no process.
Let the dobby read each run's state in its own process and spawn a pass only for a run with something to do,
or keep one long-lived loop per run instead of a fresh chain of three processes every 30 seconds.
Measure the result as lym process starts and CPU seconds per hour with ten runs in flight.
