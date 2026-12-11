# parentlock: read an exited, unreaped lock holder as dead

On Linux, a process that has exited but has not been reaped by its parent still answers signal 0 and keeps its start time.
`parentlock.ProcessAlive` therefore read such a zombie as live.
A dead holder kept the parent lock, and stalled the queue behind it, until its parent reaped it.

`ProcessAlive` now checks `proc.IsRunning`, which excludes zombies, in place of `proc.IsAlive`.

The change reaches every user of `ProcessAlive`, not only the parent lock.
That includes queue tickets, landing-queue entries, wait and pause records, and move records:
each now treats a zombie owner as dead.

A Linux test in `internal/parentlock` checks that a running child reads as alive,
and that the same child reads as dead once it has exited and before it is reaped.

## Not fixed here

On Windows `proc.StartTime` returns no start time, and `proc.IsRunning` is the same check as `proc.IsAlive`.
This change therefore does not alter Windows behaviour:
`ProcessAlive` there still cannot tell a recycled pid from the dead holder by start time.

## Merge danger

**Door:** two-way
**Blast radius:** liveness
