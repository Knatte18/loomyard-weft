```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over this round's change set (F1, F2, F3 and F5 code).

**MEDIUM: `ParseVerifyRun` in `internal/runplan/verifyparse.go`, the `complete && len(failures) > 0` early return, and `gateslot.ReportedFailures`' `complete`**
A report that holds one named test drops the package identity of a binary that crashed or was stopped, and still counts as complete.
- **Crash input:** `pkg/a` has `TestA` fail, then exits or panics outside a test (`os.Exit` in a later test or in `TestMain`).
  - The counter suppresses the package failure because `failedPackages[pkg]` is set (`internal/gatecli/counters.go`, `observePackageOutcome`).
  - The report therefore lists only `pkg/a TestA:`. `named` is true, so `complete` is true, and the result is `pkg/a.TestA` alone.
  - The positional read, which the code used before, added package `pkg/a` through `crashed || !summarized`.
- **Timeout input:** a tier run lists `pkg/a TestA:` and also a cause line, such as a tier timeout or a process or memory cap (`internal/gatecli/tierrun.go:172-203` appends these to `causes`).
  - `ReportedFailures` ignores the cause line, so `complete` stays true.
  - The hung or killed package `pkg/b`, which has no fail event, gets no identity at all.
- **Contract:** the unchanged doc sentence still says a package identity "also covers a test binary that crashed (a panic, a fatal error, a timeout) or exited before reporting its result. Such a binary hides every test it never ran." That does not hold for a log with a report.
- **Summary file:** Open risks in `_lym/landing/summary.md` names only the same-package crash, not the cause-line case.

**LOW: report-derived `Tail` in `ParseVerifyRun`**
`VerifyFailure.Tail` is documented as "the last lines of the identity's output", but a report-derived tail holds the first lines.
- The counter keeps the first `failureLines` (8) lines, and `capTail(r.Lines)` passes them through.
- For a panic or a package failure outside any test, `failuretrace.Locations` and the fixer findings now see at most those 8 lines, where the positional read gave up to 40 trailing ones. A user frame below line 8 is lost.

**Checked with nothing to report**
- **`ReportedFailures` on specific inputs:** `its output:` blocks, lint and vet runs, a cut line, a run that names nothing and a log with no report all behave as its comment says.
- **Positional read:** `parseGoTestOutput` resets at result lines, and the opaque fallback still applies.
- **New tests, traced by hand against the pre-fix code:** the report row, the three leak and crash rows and the `loomshed` row each fail with the defect in place.
- **`unreachableGit`:** any git call panics, and both `TestFailBatch_RecordsSuspectBlobs` inputs reset `Git` to nil.
- **Report paths in `failuretrace`:** module-relative paths in report lines still place.

**Extra tool calls**
- One grep of `internal/gatecli/tierrun.go`, to see how timeouts, caps and unfinished tests reach the report; my context did not hold that file.
