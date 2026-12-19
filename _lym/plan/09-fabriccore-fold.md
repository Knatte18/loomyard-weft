# Card 9 — fabriccore-fold

**Edit:**
- `internal/fabriccore_test#TestDropLocalActsOn`
- `internal/fabriccore_test#TestDecideRemoteReset`
- `internal/fabriccore_test#TestClassifyRewrite`

**Delete:**
- `internal/fabriccore_test#TestDropLocalActsOn_CountErrorIsReturned`
- `internal/fabriccore_test#TestDecideRemoteReset_ReadErrorIsReturned`
- `internal/fabriccore_test#TestClassifyRewrite_ReturnsAnAncestryError`

**Intent:**
Fold `internal/fabriccore`'s single-case tests that sit beside a table of the same rule into that table (D1).
A search of the package's tests for a function tested by both a table and a lone test found these three, all error paths; every other lone test is the only test of its function or a flow.

- `TestDropLocalActsOn_CountErrorIsReturned` becomes a row of `TestDropLocalActsOn`: the row struct gains a `countErr error` field the count callback returns, and the loop asserts `errors.Is(err, tt.countErr)` and a false answer when it is set.
- `TestDecideRemoteReset_ReadErrorIsReturned` becomes a row of `TestDecideRemoteReset`: the row struct gains a `readErr error` field the read callback returns, and the loop asserts the error and `RemoteResetSkip`.
- `TestClassifyRewrite_ReturnsAnAncestryError` becomes a row of `TestClassifyRewrite` with its history, tips and earlier list:
  the row struct gains an `ancestryErr error` field, and when it is set the loop hands `ClassifyRewrite` an ancestry function returning it in place of `tt.history.ancestry`, then asserts `errors.Is` on the error.
  `fakeHistory` stays a `map[string][]string`, so no other row literal changes.

Every other row of the three tables keeps its inputs and expected values, and its loop still fails on an unexpected error.
The package loses three top-level tests; the rows add no time to the tier0 run.

**ImpactSummary:** Test-only inside internal/fabriccore: three lone error-path tests become rows of their tables, no production code changes.

**Commit:** 9: Fold fabriccore's lone error-path tests into their tables
