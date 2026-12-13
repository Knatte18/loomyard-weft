# Capture a stalled pusher's goroutine stacks before the takeover ends it

A pusher can keep its target's lock and stop attempting its push.
The liveness takeover ends such a holder after an hour, but it ended the holder with SIGTERM and then SIGKILL,
and a spawned pusher's standard error went to the null device.
No trace of where the holder blocked survived, so the stall's cause could not be found.

Now the takeover captures the holder's goroutine stacks first, and its log line names the file that keeps them:

- A spawned pusher appends its standard error to a file per target beside its lock, `<target>.stderr` under the hub's `.lym/pusher/`.
  A pusher empties that file when it takes the lock, so the file holds only the current holder's output.
- Before `endHolder` ends a stalled holder, it sends that process SIGQUIT through the new `runproc.QuitRecord`.
  A Go process prints every goroutine's stack to its standard error on SIGQUIT and then exits.
  `endHolder` then copies the stderr file to `<target>.stalled.stderr` and ends what is left through `runproc.EndRecord`, as before.
- The takeover's log line, `took the lock over`, gains a `stacks` attribute that names the kept file.

## Design decisions

- **The stacks go through the spawn's standard error, not a signal handler in the pusher.**
  The runtime prints the SIGQUIT dump from its own signal handler.
  It does so even when every goroutine is blocked, which a handler goroutine that writes a profile could not promise.
- **The holder empties the stderr file when it takes the lock, and a spawn only appends.**
  A spawn that truncated the file would wipe the output of a live holder.
  A loser of the lock race is one such spawn.
  The lock serializes the emptying, so each file holds only one holder's output.
- **The takeover copies the file before taking the lock.**
  The new holder empties the stderr file when it takes the lock, so the dump moves to `.stalled.stderr` first.
  The next stall's copy overwrites it.
- **The copy is kept only when the stderr file was written after the SIGQUIT, with a one-second allowance for a coarse file-system clock.**
  A holder whose standard error goes elsewhere leaves an older file: one started by hand, or one an earlier build spawned.
  Naming that older file as the stall's stacks would mislead, so `stacks` stays empty instead.
- **`QuitRecord` lives in `runproc` and signals only a live record of the owner, matched by start time, and that process alone.**
  The caller and its ancestors are never signalled.
  It keeps the rule that a registered process is signalled only through `runproc`,
  and it gives the takeover's SIGQUIT the same registration check that `EndRecord` applies.
  It does not signal the group, so a git child the holder waits on keeps running until `EndRecord` ends it.
  The dump therefore shows the holder still waiting on that child.
  `PATTERN-child-processes` lists `QuitRecord` beside the end functions.
- A process that exits on SIGQUIT counts as ended.
  Without that, a holder that exited on the quit left `EndRecord` nothing to end, and the takeover logged a holder it could not end.

## Check by hand

- On the next real stall, check that `.lym/pusher/<target>.stalled.stderr` holds a `SIGQUIT: quit` dump and that the takeover's log line names it.
  `TestLockOrTakeOver_EndsOnlyAStalledHolderProcess` covers this with a test binary as the holder, never with a real `lym loom pusher`.
- A pusher an earlier build spawned has its standard error on the null device.
  A takeover of such a holder keeps no stacks, and only pushers spawned after the next deploy are covered.

## Merge danger

**Door:** two-way
**Blast radius:** runpusher
