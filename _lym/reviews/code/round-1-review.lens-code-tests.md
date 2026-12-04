```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or fixes, find the test that pins it, and flag narrow or redundant tests.

**Per critical behaviour, the test that pins it**

1. **The local retry does not rerun a failed run whose log holds a NuGet restore error, even when the log also holds a shortage marker's words.** This is the fixed bug.
   - Pinned by `TestRetryTier/NuGetRestoreErrorIsNotAShortage` (`internal/gatecli/tierrun_test.go:148`).
   - The row expects 1 attempt and exit 1. With `wantAnnounced` empty, it also checks that stderr is empty.
   - Before the fix, `failedOnShortage` returned "resource temporarily unavailable" and a second attempt ran. The row fails then, so it was red before the fix.
2. **The farm attempt is not rerun locally when its log holds a NuGet restore error with the shortage words.** This is the route the board entry saw.
   - Pinned by the new `TestFarmRerunCause` row (`internal/gatecli/farmroute_test.go:53-57`), which expects an empty cause, an empty signal and no pressure stop.
   - It drives a different public decision function than item 1, so it duplicates nothing. It goes into the existing table, not a new test.
3. **The closing line labels a failed run with a restore error with its code and way forward.**
   - Pinned by `TestFailedRunLabel/NuGetRestoreError` (`internal/gatecli/tierrun_test.go:750-754`), which compares against a whole literal string.
   - The label is output that people read. The only code that reads it is `loomshed`'s `failedRunsLine` and `verifybudget.failed` (`internal/loomshed/verifygate.go:383`, `verifybudget.go:104`), and they pass the line through as text. So no behaviour that something else relies on breaks if the label changes.
   - Not critical. The existing rows in that table follow the same pattern.
4. **`report` sets `runEnd.restoreError` from the log** (`internal/gatecli/run.go:819`).
   - No test pins this wiring. It only feeds the label, so a break mis-words the closing line and does not land wrong code or corrupt a record. Not critical, so no finding.
5. **A rerun after a shortage or crash whose rerun log holds a restore error carries no shortage** (`tierrun.go:710`, `farmroute.go:368`, both through `failedOnShortage`).
   - No row pins it. It is a single case whose behaviour item 1 already covers through the same function, so no finding.
6. **The other restore codes, NU1100 to NU1103, and the rule that a NuGet warning such as NU1801 still counts as a shortage.**
   - No rows pin them. They are single cases or keys, so no finding.

**Narrow or redundant tests:** none. All three additions are rows in existing table tests, each on a distinct public function. Each asserts against literals and never against `nugetRestoreError` or another helper the code under test uses.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:** none. My inherited context already held the diff, the test harnesses (`TestRetryTier`, `TestFarmRerunCause`, `TestFailedRunLabel`) and the code that reads the closing line.
