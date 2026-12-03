```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F1, F2 and F3 code changes (fix-code-correctness lens).

**Findings**

1. **MEDIUM** — `recordJudgeEnded` (`verify.go`, called from `runAgent`'s non-Done branch).
   - **Summary:** it fails when the records differ from their commit, and `runAgent` then returns that error instead of the judge's Stuck outcome. `recordGuardHalt` deliberately skips the write in that case.
   - **Evidence:** `WriteRecords` (`recordsguard.go:157-159`) returns an error when `records.Mismatch` is true.
   - **Input:** the judge edits `scope.json` or `judged.json` and then ends non-Done, for example after the judgement entry fails its attempts.
   - **Before the fix:** the pass ended Stuck with the mark open, and the next resume's guard named the hand edit.
   - **After the fix:** `runAgent` returns `outcome, pointer, nil, err` with `err` non-nil, which aborts the pass.
   - **Possible fix:** read `ReadRecords` first and skip the write on `Mismatch`, as `recordGuardHalt` does, or tolerate that error here.
   - **Not covered by a test.**

2. **LOW** — `recordJudgeEnded`, probe failure.
   - **Summary:** a `Seats.Probe` error after a non-Done judge now turns the Stuck into a hard error.
   - **Evidence:** `fmt.Errorf("drift: %s: probe the judge's chair: %w", ...)` returned from `runAgent`'s non-Done branch.
   - **Reachability:** `settleOpenSession` already treats a probe error the same way, so this is consistent but newly reachable on this path.

**Checked, no finding**
- **`changeTime`:**
  - A mark with `GuardHalt.At` empty and `EndedAt` set takes the `else if` branch.
  - A file modified more than a second after `EndedAt` gets the "after the judge session ended" wording.
  - A returned halt's `At` still takes precedence.
- **`recordGuardHalt`:** the clean non-returned check clears `EndedAt` and sets `CheckedAt`. Other cases write back `mark.EndedAt`. A stale mark can only carry an `EndedAt` that a clean check has not yet cleared, which is correct.
- **`resumeJudgeSession`:** the closure sets `CheckedAt`, `GuardHalt = nil` and `EndedAt = ""`. The snapshot retake follows, so the new window start precedes only writes the new snapshot already holds.
- **F2:** `now` is read before the scan. `changeTime` and `recordGuardHalt` take the same `now`, so the existing rows keep their stamps.
- **Tests:** the fixer's red-check showed the F1 row and the F3 assertion both fail with the code broken. F2 has no test, which the rubric accepts.
- **Other callers:** `runAgent` has no other caller that passes a non-Done outcome. `judgeparent_test` hits the error path, which is unchanged.

**Tool calls:** 1. I read `WriteRecords` in `recordsguard.go`, because my context lacked its mismatch behaviour. No throwaway repositories created.
