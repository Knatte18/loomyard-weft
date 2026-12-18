```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F1, F3, F5, F6) under the fix-proposal lens.

No findings.

- F3: `lock.AcquireWriteLockWithin` is exported, takes `(lockPath, wait)`, returns the same `(*FileLock, bool, error)` triple as `TryAcquireWriteLock`, and runs the same `refuseTrackedTree` check. The `!locked` refusal still works, so a held lock now refuses after `ProbeGrace` (250ms) instead of at once. I found no failure case. Callers that compare against `ErrShedBusy` see the same error, only later. The gate passed, so no existing busy test broke.
- F5: the new doc line holds in both comments. `passWatchesNothing` reads the parent lock records and the batten-watched marker, and its own doc states both conditions.
- F6: the replacement line is 113 characters of text, under the 120 limit. It keeps the file's line count, which matters because the file sits at the cap. It also restores the sentence the bullet relies on.
- F1: the added bullet names the ratchet change from 1273 to 1271. The validator accepted the description.

Remaining risk: `shedengine/goto.go` and `failedstop.go` still take the run lock with no wait. The review left them alone unless a caller runs them while the child runs, so this is no new finding.

Tool calls made:
1. `grep` of `AcquireWriteLockWithin` in `internal/lock/lock.go`, plus the files naming `ErrShedBusy`. My context showed neither the function's signature body nor the list of busy-refusal callers.

I created no throwaway repositories.
