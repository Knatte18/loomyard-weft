```yaml
lens: fix-proposal
outcome: reported
```

Checking the review's proposals as carried out (F1–F4, F6–F9) for cases where the proposal itself is wrong.

**One finding**

- **MEDIUM**: `internal/gatecli/run.go`, `report()`: `prebuiltLost: lost &amp;&amp; record.ExitCode != 0`, F1's "failed run whose log holds the notice".
  - **Summary:** a run with a real test failure is classed as having judged no code when only its budget re-run lost the binary.
  - **Case:** a run fails a real test and also has a touched package over its time budget. The narrowed re-run builds or reuses `lym`, and the binary vanishes during that re-run. The re-run's notice then lands in the first run's log, whose exit code is non-zero because of the real failure.
  - **Result:** with no other judged failure, the call closes with `PrebuiltLostLine`, skips the cold fixer, does not stop `--stop-on-fail`, and the landing gate treats it as transient. That is the F1 defect again, inside one run.
  - **Evidence:**
    - `internal/gatecli/budget.go:232-236`: `checkBudget` skips only results that judged no code, so a run that failed a test is still re-run.
    - `budget.go:300`: `result.log = append(result.log, again.log...)`.
    - `budget.go:311-319`: the first run's exit code is kept when it is already non-zero.
  - **Possible change:** read the notice from the first run's own log, before the budget re-run's log joins it, for example as a flag on `tierResult` set per attempt. When the re-run alone supplied the exit code, take the flag from the re-run.

I found no breaking case for the F2, F3, F4, F6, F7, F8 or F9 proposals. For F4, `rebaseAfterParentMerge` clears `FixerHead` (`finalize.go:1339`), and `repairedEarlier` reads `JudgedSpent` rather than `FixerHead`, so the extra write changes neither.

Tool calls made (4 of 6), no throwaway repositories created:
- grep of `FixerHead` readers in `internal/landingshed`: my context did not show `endSpent` or `rebaseAfterParentMerge`.
- grep of log appends in `internal/gatecli/budget.go`: the file was not in my context.
- read of `budget.go:215-325`: needed to see which results are re-run and how the re-run's log and exit code merge.
- no fourth read of other files; the third call settled the finding, so the count is 3.
