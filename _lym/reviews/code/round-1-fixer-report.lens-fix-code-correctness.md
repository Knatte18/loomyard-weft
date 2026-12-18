```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check that the code changed by the fix is correct.

- **LOW**: `_lym/landing/summary.md`, first paragraph (the F6 edit). The new line "These writes are the owner write, a run's status write, the ahead_of write and the machine registration a catch-up makes." is 121 characters. The prose rule says a line of 120 characters or more breaks it, so split or reword the sentence.

I found no correctness defect:

- **New row `OwnerSyncWhoseLockStaysHeldIsRetried`:** attempts 1 and 2 defer on the held lock. Attempt 3's sync gets `ErrPushLockBusy` from `commitDirty`, which `pushOwnerAttempt` turns into nil. The third sleep releases the lock and attempt 4 lands, giving three waits. The fixer saw the row fail with that branch removed and pass with it restored.
- **Doc edits (F4, F5):** they match what the code does, and no signature or behaviour changed, so no caller is affected.
- **F6's claim:** `SetAheadOf` goes through `writePushed`, as the sentence says.

I created no throwaway repositories.

Tool calls:
- One `grep` of `internal/boardengine/board.go` for `SetAheadOf` and `writePushed`, because my context held only the review's claim about that path.
