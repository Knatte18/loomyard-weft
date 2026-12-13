# runpusher: take over the lock of a pusher that stopped attempting

A pusher could stop attempting while it kept its target's lock, and every later pusher then exited in its favour.
After a machine wake this left the board and other targets unpushed for days.

A new pusher that finds the lock held now checks whether the holder has stalled.
If it has, it ends the holder through `runproc`, takes the lock and pushes.
A start spawns a pusher over a stalled holder too, where it used to count the lock as taken.

**The cause of the stall is not found or fixed.**
This change recovers from it: a pusher can still hang, and its target then waits over an hour and for the next start.
In the loomyard hub's logs, the last board push was logged at 2026-12-09 11:42:12 CET,
and every board pusher from 11:43 found the lock held.
That day's hibernate was at 12:01, so this stall appears to have begun without a suspend.
Unverified candidates are an unbounded file lock (the push round's, the ledger's or a state lock),
or a local git call whose pipes another process holds open.

## Design decisions

- **Stalled** means the holder took the lock over an hour ago and its owed attempt has been due for over an hour.
  The times are wall-clock times, so hours asleep count.
  A push that itself runs that far past its due time is ended too.
- Each pusher writes a holder record beside its lock: pid, process start time, when it took the lock,
  and, while it waits on the push-now mark, its last wake.
- The recorded process is ended only while its start time still matches.
  With a missing or stale record, the target's pushers registered over an hour ago are ended instead.
  Only processes registered under the hub's owner are ever ended.
- A holder that cannot be ended is written into the owed ledger entry (`declined` and the new `takeover_failed_at`),
  and starts then spawn no pusher over it for an hour.
- A start judges the due time on the default push timing,
  so under a longer configured timing it may spawn a pusher that then defers.

## Check by hand

- Nothing was run across a real suspend, or against a pusher already hung under the old build.
- `internal/runpusher/run.go#pushUntilLevel`: the wait the stalled holder blocks in is unidentified.
  A takeover destroys the evidence, so take a goroutine dump of a stalled holder before anything ends it.
- `internal/runpusher/holder.go#endHolder`: check that the fallback to registered pushers reaches a pusher
  started by the old build, which wrote no holder record,
  and that a holder registered nowhere is logged and left running.
- `internal/runpusher/holder.go#holderStalled`: two new pushers racing must not end the one that just took over.
  The lock's age guards this; the race itself has no test.
- `internal/runpusher/holder.go#attemptDeadline`: check that a landing holder waiting on the push-now mark
  is judged by its last recorded wake.
- `internal/runpusher/start.go`: check the one-hour back-off after a failed takeover.
- `internal/runpusher/takeover_integration_test.go`: the `TestRun` rows fake the lock and the ending of the holder;
  only this test takes over a real held lock, and it is skipped on Windows.
  The wait in `endHolder` for the ended holder's lock to come free has no test that fails reliably without it.

## Merge danger

**Door:** two-way
**Blast radius:** runpusher
