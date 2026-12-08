```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 change set. All findings come from F5, whose twins were only partly updated.

1. **LOW**: `_lym/landing/summary.md`, `## Design decisions`, first bullet (left unchanged).
   - Summary: "The cost is about two seconds of wall time per budget re-run" is now false for a farm run's re-run.
   - Evidence: `budgetRerun` reads `busyBefore` only when `result.record.Host == ""`, and reads after only when `again.record.Host == ""`. A farm re-run therefore costs no probe time, and a farm run that falls back to this machine costs one second.

2. **LOW**: `_lym/landing/summary.md`, `## Package time budget under host load` (next to the rewritten sentences).
   - Summary: "`judgeBudget` takes the larger of the two shares" assumes two reads always happen.
   - Evidence: the sentence just above now says the before-read happens only when the first run was on this machine. A farm fallback has one share.

3. **LOW**: `internal/gatecli/doc.go:588` and `pattern/PATTERN-test-speed.md:299`.
   - Summary: both still say a local re-run is unconfirmed when other work kept the host busy "just before or after it", with no condition on the before-read.
   - Evidence: after F5, a farm run whose re-run falls back to this machine never reads before it, so load seen only before it does not count. The `hostBusy` field doc and the `budgetRerun` doc in `budget.go` were updated to say this, but these two were not.

4. **LOW**: `internal/gatecli/budget.go`, the new inline comment in `budgetRerun`.
   - Summary: "A farm run's re-run goes to the farm" is not always true.
   - Evidence: `doc.go` says "The budget re-run then runs on local slots of its own instead" when the farm refuses the follow-up run or returns no verdict. The `budgetRerun` doc comment's "read just after the re-run" covers that case, but the inline comment denies it.

I made no tool calls and created no throwaway repository.
