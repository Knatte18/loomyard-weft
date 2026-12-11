# parentlock: read an unreaped lock holder as dead

`parentlock.ProcessAlive` decides whether a parent-lock holder, a queue ticket owner, a landing-queue entry, a wait record's writer and the other records judged by it still live.
It checked the pid with `proc.IsAlive`, which sends signal 0, then compared the start time in `/proc/<pid>/stat` to the recorded one.
On Linux a process that exited before its parent reaped it is a zombie: it still answers signal 0 and its stat still holds the start time, so it read as live.
A holder that died unreaped kept the parent lock, and every run queued behind it stalled, for as long as its parent left it unreaped.

`ProcessAlive` now asks `proc.IsRunning`, which is `IsAlive` plus a check that the stat state is not `Z`.
The recycled-pid check by start time is unchanged.
The package doc's liveness section and the function's doc comment say an unreaped owner is not alive.

## Tests

`TestProcessAlive_UnreapedHolderReadsAsDead` (tier 1, Linux) starts a `sleep` child, checks it reads as alive, kills it and waits for its exit with `waitid(WEXITED|WNOWAIT)`, which leaves it a zombie.
`ProcessAlive` must then report false.
It fails on the old code, which reported the zombie as alive.

## Design decisions

- Windows is left as it is.
  There `proc.StartTime` reports no start time, so writers record an empty one and a recycled pid still reads as the dead holder.
  `proc.IsRunning` equals `proc.IsAlive` on Windows, so this change does not alter Windows behaviour;
  telling a recycled pid apart there needs a recorded creation time, a record-format change beyond this fix.

## Merge danger

**Door:** two-way
**Blast radius:** parentlock
