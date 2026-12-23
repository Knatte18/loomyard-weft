```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that the fixer applied as written, using the fix-proposal lens.

**Findings**

1. **LOW: F5, `internal/weaverengine/run.go` in `runBatch` (the proposal covers one of two failed-stop paths).**
   A resumed attempt that committed a secret and whose strand also fails to stop still reports only the failed stop.
   In `resume.go`, `resumeAttempt` drops `settleAttempt`'s `out` and returns `stopErr.Error()` alone. `resumeStrands` turns that into the stuck reason.
   The parent learns of the secret one call later, from `stopRecordedStrands` and then `judgeOpenBatch`. That is the delay F5 complained about.
   The same gap for `needs_parent` was there before this fix.

2. **LOW: F3, `contracts/stencils/shed/shed-template-driver-guide.md:36` (the opening clause says more than the code does).**
   The line reads "Only a clean merge survives: a merge-in whose conflicts were resolved by hand, made after the running attempt reported, fails that attempt."
   A hand-resolved merge made before the report survives. The reported `head_sha` then equals HEAD, so the walk in `reconcileReportHead` never calls `MergeRejection`.
   The part after the colon is accurate. "Only a clean merge survives" is not, and a mid-attempt `merge-in` is the case this paragraph is about.

**Checked with nothing to report**
- **F1, F2, F6, F7 and F10 to F13:** I built no case where the proposal gives a wrong result or breaks a caller.
- **F4:** the new conflict-record heading affects no reader I found, since the last-routed comparison is over findings.
- **F5, long causes:** the combined cause still keeps the secret hits and the stop command within the clipping limits, except possibly with a very long hit list.
- **F9:** the old callers of `ParseVerifyFailures` did go through `websterengine`, and the retired `verify_gate` value is refused in `config.go`.

Outside F6's scope: an attempt that reports FAILED, or is lost, after committing a secret still climbs to the next model, because only recordable verdicts run the check.

No throwaway repositories created.

Tool calls:
- `grep` of `stopReason`, `truncateCause` and `clipBytes` in `run.go`: my context stopped before them, and they decide what F5's joined cause keeps.
- `git grep` at `50dcbeaf6` and in the current tree for `ParseVerifyFailures`, the `verify_gate` refusal and the last-routed conflict: none of these sites were in my context.
