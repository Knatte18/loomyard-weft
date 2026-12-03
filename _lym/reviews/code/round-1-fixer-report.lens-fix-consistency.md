```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F3 change set against its surroundings.

**Findings**

1. **MEDIUM.** Changed text: F3's rename of `TestRecordInterruptedStop_KeepsTheRunDirThroughTheSweep` to `TestRecordInterruptedStop_RecordsTheStopAndLeavesTheStrand` and removal of its sweep assertion (`internal/shuttleengine/stop_test.go`).
   - **Summary:** the change description was left unchanged. It names a test that no longer exists and says that test pins the sweep keep.
   - **Evidence:** `_lym/landing/summary.md`, under `## Tests`, reads: "`TestRecordInterruptedStop_KeepsTheRunDirThroughTheSweep` pins the record (`stopped`, interrupted, no strand removal), that a guid with no record is no error, and that the sweep keeps the directory afterwards with no live strand."
   - The sweep keep is now pinned by the interrupted-run row of `TestSweepOrphans_AgeGuardAndLiveGuid` (`internal/shuttleengine/rundir_test.go`).
   - An edit to this file needs `lym loom validate-description` run afterwards.

I found no other stale twin in what I read: the `RecordInterruptedStop` lines in `internal/shuttleengine/doc.go`, the orchcli comments on `recordStop` and `stopOrch`, and the audit-set justification and entry all still agree with the change.

**Tool calls**

1. `git grep` for the old test name and `RecordInterruptedStop`, plus the relevant `doc.go` passages and a listing of `_lym/landing`: my context did not show the package docs or references outside `internal` and `docs`.
2. `cat _lym/landing/summary.md`: the change description was not in my context.

No throwaway repositories created.
