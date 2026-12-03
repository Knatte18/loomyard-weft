```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (`dobbyintake.go`, `dobbyintake_integration_test.go`).

no findings

- `unrecordedOpenIssues`: `git diff` of `dobbyintake.go` against the merge base printed nothing, so the function is back to its base text. A failure of `HubRepoURL`, `hubissues.Open`, `store.Load` or `ReadOpenIssues` returns that error with a nil list. For a successful read, only issue numbers missing from `RecordedIssues()` are listed, each with its read's `Untrusted`.
- Removed `unrecordedIssues`: tier1 compiled and passed `./internal/beamcli` (341 passed, 0 failed), so no caller in the package is left broken.
- Test: the single `ImportIssue(outsider)` call fails the test on error and still creates `outsider-bug` with its outsider mark. Dropping the fold of #8 into `inherits-full` leaves the expected slugs and `NoteView` values unchanged.
- The fix added no test.

Tool calls: none.
