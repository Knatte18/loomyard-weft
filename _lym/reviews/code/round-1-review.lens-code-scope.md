```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff of `fc824689a` to the decisions that ask for it (lens code-scope).

**Per change** (all in `internal/loomcli/smoke_helpers_test.go`)

| Change | Traces to |
|---|---|
| C1: the deadline after a kill at the deadline is `fixtureProcessPatience` (line 470) | G1, G2 |
| C2: the deadline after a pusher kill at or past the deadline is `fixtureProcessPatience` (line 448) | G1 |
| C3: the failure message prints `fixtureProcessPatience` (line 467) | Forced by C1 and C2 |
| C4: the doc comments of `fixtureProcessPatience` and `waitForFixtureProcessesToExit`, and the inline pusher comment | Forced by C1 and C2 |

No change is unrequested scope.

**Per decision**

| Decision | Built by |
|---|---|
| G1: give the second wait, how long a killed process has to disappear, its own bound, `fixtureProcessPatience` | C1 and C2, in part: a pusher killed before the deadline is left out (finding 1) |
| G2: the `APlainProcessAfterItsPatience` row's limit after the kill rises from 100 ms to 10 s | C1, in full: the row's `sleep` is killed at the deadline, and line 470 then sets 10 s |
| A1 (Added after Discussion): no test seam, no test added | Honoured: the diff adds no test |

**Findings**

1. **Severity:** MEDIUM. **Class:** scope. **Location:** `internal/loomcli/smoke_helpers_test.go:447`
   - **Summary:** a pusher killed before the deadline still gets only what is left of the current wait to disappear, not `fixtureProcessPatience`.
   - **Evidence:** lines 442-450 kill the pusher but renew the deadline only when `!time.Now().Before(deadline)`. With a patience of 100 ms, a pusher killed at 0 ms has 100 ms to vanish, and one first seen at 90 ms has about 10 ms. At the deadline the loop finds only killed pids, so `killedAnother` stays false and line 467 fails the test. Its message then says the process still runs 10 s after the kill, which is untrue.
   - **Reach:** no current caller pairs a short patience with a pusher. The only 100 ms caller runs `sleep` (`fixtureprocesses_integration_linux_test.go:31`), and the others pass `fixtureProcessPatience` (`smoke_helpers_test.go:388`, `smoke_test.go:156`, `fixtureprocesses_integration_linux_test.go:33`). With those 10 s callers, a pusher first seen late in a wait still gets only the remainder.
   - **Constraint on a fix:** the inline comment at lines 446-447 limits renewal on purpose, so that pushers that keep appearing never hold the cleanup open. A fix has to keep that property.

Tool calls: none. Throwaway repositories created: none.
