```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set (F1, F3, F5, F6) for twins left unchanged and for sibling sites that disagree with the changes.

**Findings**

1. LOW — `internal/shedengine/goto.go:93`, `goto.go:256` and `failedstop.go:54` (F3's sibling set).
   - Evidence: `Run` and `Step` now take the run lock with `AcquireWriteLockWithin(…, lock.ProbeGrace)`. Both Goto paths and the failed-stop path still take the same run lock with `TryAcquireWriteLock(req.LockPath)`.
   - The review said to leave them "unless a caller runs them while the child runs", so I don't count this as a miss.
   - The set is now mixed. A dobby probe that holds the lock briefly can still refuse a Goto or failed-stop that starts at the same moment. The `ErrShedBusy` tests for Goto (`goto_test.go:128`) are unchanged and unaffected.
   - Left unchecked: whether either path runs while a child is running.

2. No finding on F5: `grep "as passWatchesNothing"` finds no remaining text in `internal/**/*.go`. Both doc comments now state their conditions on their own.

3. No finding on `ErrShedBusy` tests: `run_persist_test.go:468`, `step_test.go:450-474` and `goto_test.go:128` assert busy refusal. A held lock is still refused, now after a 250ms wait. They should pass, and the gate reported 0 failures.

**Sets I left unchecked:**
- F1: whether `cmd/lym/filelength_test.go` holds 1271 for `innerrun.go`. I took this from the review's "Rejected" section.
- F6: the 1000-line cap of `doc.go`. The edit swaps one line for one line, and the gate guards passed.

**Tool calls:**
1. One `grep` run in `bash` for `TryAcquireWriteLock(…LockPath` across `internal`, to find the twins of F3's two changed sites. My context lacked a repository-wide search.
2. The same call also grepped `as passWatchesNothing` (F5's set) and `ErrShedBusy` in tests, for the same reason.

No throwaway repositories created.
