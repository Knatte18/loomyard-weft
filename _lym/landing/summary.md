# Recover a stalled in-process pusher without a dobby restart

The dobby runs its pushers on goroutines of its own.
Until now, such a pusher that stalled kept its target's lock until the dobby restarted, and no goroutine stacks of it were kept.
A takeover started inside the dobby now recovers that lock, as a takeover of a separate pusher process already did.

When the holder record names the running process, `endHolder` in `internal/runpusher`:

- writes the goroutine stacks of the whole process to the target's stalled-stderr file;
- cancels the context of that one pusher, which leaves the dobby and its other pushers running;
- waits up to a minute for the lock before the new pusher takes it.

A takeover from another process still refuses to end a hosted pusher.
A holder that ignores the cancel for that minute keeps the lock, and the owed entry says that a dobby restart frees it.

## What a cancel now ends

Several blocking calls on the pusher's path ignored their context, so the cancel alone would not have freed the lock.
These now end with the pusher's context:

- a remote git command, which is killed as at its deadline;
- the waits for the remote-refs lock, the push round lock and round window, and every unbounded wait for a push lock;
- the pause gate waits and the backoff between push attempts;
- the board push, the origin reconcile, the rescue pushes, and the parent's fetches, refreshes and done writes,
  which carried no context before.

A push ended this way stays owed.
It writes no failed-push record or notice, counts as no failure of the remote host, and posts no rescue alarm.
A cancelled pusher that runs a push round leaves the pushes other processes queued to their own rounds.

## Design decisions

- A local git command is never killed, since a kill could leave a half-written index or ref.
  Such a command blocked for good still needs a restart of the dobby.
- Lock waits that already have a bound, half a minute at most, run out instead of being cancelled.
  The one-minute wait of the takeover covers them.
- The local removal of a pair inside a reconcile or a hand-over does not take the context.
- A blocked file lock cannot be interrupted on every platform.
  A cancelled wait therefore returns at once, and a goroutine left behind releases the lock if it still gets it.

## Behaviour to know in review

All network calls of a hosted pusher now pass the pause gate its own context carries, where some used the dobby's gate.
The board's pusher still yields to a pause of the hub, and the other pushers still pass one.

Other callers that already gave a board write or a pull a context, such as a claim, now have a running remote call ended by it too.

## Tests

No top-level test function or test file is new.
The cancelled remote command, the cancelled push in a shared round, the board push under an ended context
and the takeover of a stalled hosted pusher extend existing tests.
The cancelled lock wait is a new subtest of `TestAcquireWriteLock`.
Its subtest "release succeeds after acquire" is removed: "acquire after release succeeds" makes and asserts the same release.

## Not run

No takeover of a pusher stalled on a real remote was tried by hand.

## Merge danger

**Door:** two-way
**Blast radius:** pushes
