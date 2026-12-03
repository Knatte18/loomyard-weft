```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: I ran the changed branches step by step and checked the added test rows against the code. I found one narrow wrong-result case and one weak spot, both LOW.

**Findings**

1. **LOW** — `internal/landingshed/finalize.go:1581` resets `rec.Spent = 0` when a rejected fix review gives the fixer a fresh cap. The check at `finalize.go` `gateAndFix` and `finalize_batch.go` `failAsCulprit`, `rec.Judged != "" && rec.Spent == rec.JudgedSpent`, compares `Spent` against a count from before that reset.
   - Case: a change is let through at `Spent=1`, so `Judged` is set and `JudgedSpent=1`. A later over-cap change is rejected, the fixer spends one turn on the fresh cap (`Spent=1` again), and the entry halts at the review round cap. If the cap is 1, a later resume finds `Spent >= cap` and `Spent == JudgedSpent`, so `repairedEarlier` is true.
   - The halt then says the attempts went to an earlier failure that has since passed, though a turn ran on the later failure.
   - Narrow: it needs a cap of 1, or another way to land on `Spent == cap` equal to the old `JudgedSpent`. The `Spent` reset is why a count taken at let-through time does not reliably order turns. I did not check whether such a state is reachable at the configured cap.

2. **LOW** — `isNonFailingPackageLine` in `internal/gateslot/runlog.go` accepts the hidden-count line (`... N more lines of this failure;`). That line means some package output lines are not shown, and a hidden line could be a race report or a compile error. A leak line shown beside a hidden-count line is therefore still treated as the package's only cause. The review's fix prescribed accepting this line, so I treat it as a known tradeoff, not a regression. The fixer made no test row for it.

**Checked, no finding**

- **`leakedOutsideAnyTest`:**
  - A leak line plus `exit status 1` returns true.
  - A leak line alone returns true.
  - `WARNING: DATA RACE` before the leak line returns false, because the default case returns false.
  - A non-indented line, such as a cut line or the next run header, breaks the loop and returns `leaked`, which is false when no leak line came first.
  - `failedTargets` and `TierRunFailures` still behave as the rows expect.
- **`JudgedSpent` writers:** `letThrough` sets it with `Judged`, and `rebaseAfterParentMerge` leaves it unchanged. The only writers of `Judged` are `finalize.go:1450` and `finalize.go:1534`, so no writer is missed.
- **The two `repairedEarlier` sites:** both use the same expression.
- **New test rows:**
  - The existing spent row now seeds `JudgedSpent: 2` and expects `Spent == JudgedSpent`.
  - The new row seeds `JudgedSpent: 1` and expects `still fails`. It fails if the `Spent == JudgedSpent` clause is dropped, which the fixer's red-check showed.
  - The race rows fail under the removed `return false`, as the fixer's red-check showed.
  - The `TestFailedTests` rerun rows are consistent with `failedTargets`.
- **Old attempt records:** a record with `Judged` set and no `JudgedSpent` now reads as not repaired. That is acceptable under the no-shims rule.

Calls made (1 of 6): a grep for `Spent` writes in `internal/landingshed` non-test files, because my context lacked where `Spent` is reset. No throwaway repositories were created.
