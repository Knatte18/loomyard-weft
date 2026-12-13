# Capture a stalled pusher's goroutine stacks before the takeover ends it

A pusher can keep its target's lock and stop attempting its push, so nothing reaches origin while it holds the lock.
The liveness takeover ends such a holder, but with SIGTERM and then SIGKILL,
and a spawned pusher's standard error went to the null device.
No trace of where the holder blocked survived, so the stall's cause could not be found.

The takeover now captures the holder's goroutine stacks first, and its log line names the file that keeps them.
The stall itself is not fixed here: the stacks are what a fix for its cause needs.

- A spawned pusher appends its standard error to a file per target beside its lock, `<target>.stderr` under the hub's `.lym/pusher/`.
  A pusher empties that file when it takes the lock,
  so the file holds only what was written since the current holder took the lock, by it or by another pusher of the target.
- Before `endHolder` ends a stalled holder, it sends that process SIGQUIT through the new `runproc.QuitRecord`.
  A Go process prints its goroutine stacks to its standard error on SIGQUIT and then exits.
  Once that process has exited, `endHolder` copies the stderr file to `<target>.stalled.stderr`,
  and `QuitRecord` then ends its group and the processes below it.
  A holder that outlived the SIGQUIT is ended through `runproc.EndRecord`, as before.
  When neither the holder record nor a running process identifies the holder,
  each of the target's pushers old enough to be a stalled one is treated this way.
- The takeover's log line, `took the lock over`, gains a `stacks` attribute that names the kept file.
  A takeover that keeps the file and does not get the lock logs a warning that names it.
- On Windows, which has no SIGQUIT, `QuitRecord` signals nothing.

## Design decisions

- **The stacks go through the spawn's standard error, not a signal handler in the pusher.**
  The runtime prints the SIGQUIT dump itself,
  so it does not depend on any goroutine of a blocked pusher being scheduled to write a profile.
- **The holder empties the stderr file when it takes the lock, and a spawn only appends.**
  A spawn that truncated the file, such as a loser of the lock race, would wipe the output of a live holder.
- **The copy is taken as soon as the holder has exited, before what it left is ended.**
  The lock is free once the holder is gone, and the next holder empties the stderr file when it takes it.
  `QuitRecord` takes the copy as an exit hook for this.
  The next stall's copy overwrites `.stalled.stderr`.
- **The copy is kept only when the stderr file holds the Go runtime's `SIGQUIT: quit` dump header.**
  A holder whose standard error goes elsewhere, such as one an earlier build spawned, leaves no dump there.
  Other pushers of the target write to the same file, so naming it as the stall's stacks without a dump would mislead.
- **`QuitRecord` lives in `runproc` and signals only a live record of the owner, matched by start time, and that process alone.**
  The caller and its ancestors are never signalled.
  It keeps the rule that a registered process is signalled only through `runproc`,
  which `PATTERN-child-processes` now states with `QuitRecord` in its list.
  The SIGQUIT does not reach the group, so the dump shows the holder still waiting on a git child it was blocked on.
  Once the holder has exited, its record no longer leads to that child,
  so `QuitRecord` itself ends what the holder left.

## Check by hand

- That `lockOrTakeOver` (`internal/runpusher/holder.go`) names the kept stacks on every return without the lock.
  A deferred warning does this, and no added test asserts it.
- That the guards of `QuitRecord` are the right ones before it signals a process by pid:
  the caller and ancestor skip, the start-time match and the unlisted pid.
  `internal/runproc/end_test.go` has a row for each, and one for a process that outlives the grace.
- That the dump header alone is enough for `keepStalledStderr` (`internal/runpusher/holder.go`)
  to take a file several pushers append to as the holder's stacks.
- On the next real stall, check that `.lym/pusher/<target>.stalled.stderr` holds a `SIGQUIT: quit` dump
  and that the takeover's log line names it.
  `TestLockOrTakeOver_EndsOnlyAStalledHolderProcess` covers the capture with a test binary as the holder,
  not with a real `lym loom pusher`.
- A pusher spawned by an earlier build has its standard error on the null device.
  A takeover of such a holder keeps no stacks.

## Merge danger

**Door:** two-way
**Blast radius:** runpusher
