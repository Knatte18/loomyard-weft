# Let a takeover inside the dobby cancel a stalled hosted pusher

Pushers that run on goroutines of the dobby could not be taken over when they stalled:
their lock stayed held until the dobby restarted, and no goroutine stacks were kept.

A takeover made inside the same process now recovers such a pusher.
It writes the stacks of every goroutine to the target's stalled-stderr file,
cancels that pusher's context alone, and waits up to two minutes for the lock.
A takeover from another process still refuses, since ending the holder would end the process that hosts it.

## Cancellation

The cancel only helps if the pusher's blocking calls end with its context, so the context now reaches them:

- `gitexec` kills a running remote git command when its context ends, as its deadline does, and does not run it again.
  This applies to every caller of a context-taking runner, not only to pushers.
  For example, cancelling a batten run inside the dobby now also ends a fetch or push of its pass.
- A local git command is never killed, since a kill could leave its write half done.
- The unbounded waits for a push lock, the push round lock and the remote-refs lock end with the context,
  through the new `lock.AcquireWriteLockContext`.
  A blocked `flock` cannot be interrupted,
  so its goroutine stays until the lock comes free and then releases it at once.
- The push backoff ends early.
- A push cut short this way stays owed, with no failed-push record and no notice.
- A push-round holder whose context ends stops its round and leaves other processes' queued pushes to their own rounds.

## What a cancel does not end

- A local git call, and the wait on the driver of a pair being removed.
- A wait for the lock of a local record, such as the push ledger or the board's write lock.
  A holder of such a lock that never lets go still needs a restart of the dobby.
- Bounded waits, such as a one-minute nap in a host wait or two half-minute lock waits in a row.

A pusher still blocked two minutes after the cancel keeps its lock.
How long the local git steps between these waits take was not measured, so two minutes is no proven upper bound.

## To check

- `settleParent` and `SettleRefused` in `internal/runpusher/parent.go` record no refusal once their context ends,
  so a hand-over cut short by a takeover is not recorded as a failed push.
  The check in `SettleRefused` has no test.
- `hostedHolderReleaseWait` in `internal/runpusher/inprocess.go`:
  a hand-over's wait on a removed pair's driver is bounded at two minutes on its own, so it can outlast this wait.
- `pattern/PATTERN-pair-remote.md` and `internal/runpusher/doc.go` name the waits a cancel ends;
  check them against the code, since a lock wait that takes no context is not among them.
- `endHostedHolder` in `internal/runpusher/inprocess.go` leaves a holder newer than the one judged stalled alone.
  No test covers that race.
  If the newer holder could not write its holder record, the older record is read and the newer holder is cancelled.

## Merge danger

**Door:** two-way
**Blast radius:** pushes
