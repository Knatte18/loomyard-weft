```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fix carried out as written (F1–F8, F10–F13).

Checked and found no case against them: F1, F2, F3, F4, F6, F7, F10, F11, F13, and F5's and F8's own changes apart from the note below.

1. **MEDIUM. `_lym/landing/summary.md`, "A wrong push", second bullet (F12).** It says a parent ahead of its upstream stops the landing, which is false for a parent ahead by owed landing tips alone.
   - The new text reads "a parent ahead of its upstream, a run origin has ended and a failed read of owed landings stop the landing before any merge into the parent".
   - `syncParent` in `finalize.go` returns "" when `ParentAheadByOwed` answers true, so the landing goes on.
   - The row "a parent ahead by owed landing tips is merged at its local head" of `TestFinalize_MergesWithNoLockAndGatesUnderTheLock` lands through that path.
   - `TestFinalize_LockFreePassMergesTheUpstreamTipOfAnAheadParent` stops only because the second owed read answers false.
   - Fix: say "a parent ahead of its upstream by more than owed landing tips".

2. **LOW. `finalize_recheck_test.go`, the new paused-wait subtest (F5).** The file header and the doc comment of `TestFinalize_LockRecheckAndLanding` still describe only the lock record re-check before the landing. The new subtest halts at the lock wait and never reaches that re-check.

Tool calls: none; the context held everything the lens needed. No throwaway repository was created.
