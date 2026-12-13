```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the change set, covering the proposals carried out for F2, F3, F6, F7, F8 and F9.

**LOW: F3's condition is missing from sibling descriptions** (`run.go` `Run` doc, `start.go` `Start` doc, `PATTERN-pair-remote.md` sentence from F9)
- F3 added a second condition: the holder must also have had the lock for over an hour (`cutoff.After(holder.Since)` in `holderStalled`).
- All three texts still say an owed attempt an hour past its due time is enough to end the holder.
- A concrete case: the board has been owed for 41 hours and the holder took the lock a minute ago. By these texts it is ended, but the code keeps it.
- The F9 sentence also says such a start "starts a new one". It does not within an hour of a failed takeover, nor for a mark-waiting landing holder that is still waking.
- The `loom pusher` long help (`internal/loomcli/pusher.go`, "unless that pusher left the target's owed push an hour past its due time") has the same gap.

**LOW: a lost takeover race is recorded as "could not be ended"** (`lockOrTakeOver`, `noteTakeoverFailed`, F2 fallback)
- Newcomer A ends the holder and takes the flock but has not yet written its holder record.
- Newcomer B reads the old record and finds the ledger stalled. The named pid is gone, so B falls back to `registeredPushers`. A is excluded as too young, so `ended` is false.
- B's second `Lock` fails, so B writes `Declined = reasonHolderNotEnded` and `TakeoverFailedAt` although A is serving.
- The comment "A lock still held after an end that succeeded was taken by another pusher first" covers only `ended == true`.
- The window is small, and A's next `markOwed` clears `Declined`.

No findings against the F6, F7 or F8 proposals.

Tool calls:
1. `grep` for users of `runpusher.LockPath` and `PusherDirName` outside runpusher, to see whether something else holds the pusher lock without a record. My context did not list them. Only `beamcli` uses the path, as a key.
