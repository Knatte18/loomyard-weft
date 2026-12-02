Task: check the correctness of the fixer's code and test changes (lens fix-code-correctness).

no findings

- **Webster `readOutput`:** all three callers get the stripped log: `failTimedOut`, `failHung` and the opaque-failure path. A hang or a parsed test failure never depends on the budget line, so none of them changes behaviour.
- **Webster rerun test:** the mixed first result, `failedResult()` on the rerun, and a log of `build failed: boom` plus a budget line give a single opaque failure. The report's `LogTail` then holds the build failure and no budget line. The fixer's red-check (restoring `return output, nil`) showed this test failing as `report log tail = "build failed: boom\nbudget findings: …"`.
- **Weaver `runVerify`:** the stripped output reaches `failureReport` on both its timed-out and opaque branches. The batch gate call keeps the raw output, as the review specified. The flaky-identity read of the first log stays raw; a budget line yields no failure identity there.
- **Weaver test:** the fixer's red-check showed the report and the fixer prompt both carrying the budget line when the strip was removed, so the test fails with the defect in place.
- **Bisection test:** the gate sends the whole chain to a plain failure and the prefix to a budget-only result, and the leader's own branch run passes. With the `case result.BudgetOnly()` branch removed, the fixer's red-check failed the new subtest on a stuck outcome from the fixer session. The earlier tier1 run, before the break, showed no failures.
- **`verifytree` table:** the literal `wantBudgetOnly` column replaces the computed value. Loosening `BudgetOnly()` to ignore `OtherFailuresStand` failed the "budget line beside a failed test" row (`want …, true, false`).
- **Restores:** `git status` and `git diff --stat` were empty after the restoring edits. The last restore, in `verify.go`, was not rechecked. I read its text from the edit result, and it matches the original line `r.BudgetFindings != "" && !r.OtherFailuresStand`.

I made no further tool calls and created no throwaway repositories.
