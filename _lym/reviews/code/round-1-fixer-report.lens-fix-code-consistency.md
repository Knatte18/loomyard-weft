```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix's change set for agreement with its surroundings (fix-code-consistency).

Finding sets left unchecked: none.

1. **LOW**: `Start` doc (`internal/runpusher/start.go`), `Run` doc (`internal/runpusher/run.go`) and the new bullet in `pattern/PATTERN-pair-remote.md:26-27`. All three still say that an owed attempt an hour past its due time is enough to take over.
   - `holderStalled` now also requires the holder to have had the lock for over an hour (`cutoff.After(holder.Since)`).
   - A holder waiting on the push-now mark is judged by its last wake instead.
   - The package `doc.go` and `_lym/landing/summary.md` state both conditions, so these three disagree with them.
   - The `PATTERN` bullet also says the start "starts a new one, which ends the stalled pusher". It omits that no start spawns for an hour after a failed takeover, and that a holder that cannot be ended keeps the lock.

2. **LOW**: `internal/loomcli/pusher.go:45-46`, the verb's `Long` help, was not updated.
   - It reads "unless that pusher left the target's owed push an hour past its due time: then it ends that pusher and takes over."
   - This is the same stale condition as finding 1. It also reads as if every such holder is ended, but only one the hub has registered is.

3. **LOW**: `settleLevelEntry` (`internal/runpusher/run.go`) was not extended for the new `pushledger.Entry.TakeoverFailedAt` field.
   - Its doc says a held entry "is kept with no timing and no reason".
   - It resets `FirstOwed`, `LastAttempt`, `IntervalS`, `Declined`, `CheckStop`, `LastFailure` and `Rescues`, so the new timestamp survives on a held entry.

Checked and agreeing:
- **Pusher directory:** no code lists its files, so the holder record and its state lock break no reader. The `lymdirs` docs were the only statements about what it holds.
- **New `Declined` reason:** `dobbyengine/pushsummary.go` renders it like any other reason.

Tool calls (4 of 6):
- A grep for readers of `PusherDirName` and the lock path. My context had not searched for code that walks that directory.
- A grep for takeover and running-pusher statements across Go and Markdown. My context had not searched beyond `runpusher`.
- A grep for `Declined` readers, ledger field resets and ledger docs. My context did not show who reads the new reason.
- A read of parts of `dobbyengine/pushsummary.go` and `beamcli/dobbydeps.go`. Neither file was in my context.
