# Card 5 — reader-tables

**Create:**
- `plan:internal/gatecli#TestReadResultFiles` -> `func TestReadResultFiles(t *testing.T)`

**Edit:**
- `internal/gatecli#TestCounters`

**Delete:**
- `internal/gatecli#TestReadTRXResults`
- `internal/gatecli#TestReadJUnitResults`
- `internal/gatecli#TestVSTestCounterInvocationClosesAnOpenSummary`

**Uses:**
- `internal/gatecli#readTRXResults`
- `internal/gatecli#readJUnitResults`
- `internal/gatecli#writeTRX`
- `internal/gatecli#TestRunTierEndsAVSTestSummaryWithItsInvocation`

**Intent:** Fold the results-file readers' `tier0` tests into one reader table, and the VSTest counter's invocation test into the counter table (D4).

- `TestReadResultFiles`, `tier0`, in `trx_test.go`, is the one table over the two results-file readers, VSTest's TRX reader and the JUnit reader.
  A row names its reader (`trx` or `junit`), its fixture (a TRX file `writeTRX` writes, or a `testdata/junit/*.xml` file, or a temp file as today's rows write),
  and its wanted counts and failures; a TRX row also wants its run messages and `read` flag, a JUnit row its error.
  It holds every case of `TestReadTRXResults`'s four subtests and `TestReadJUnitResults`'s seven rows.
  It replaces both, and `junit_test.go`, then empty, is removed with `git rm`.
  `TestResultsArgsRefusal` is a refusal table of its own and stays.
- `TestVSTestCounterInvocationClosesAnOpenSummary`'s two cases become rows of `TestCounters`.
  A row gains an optional `boundary func(c *vstestCounter)` step, as the source test has, and optional lines written before it:
  such a row calls `startInvocation`, writes those lines (`Total tests: 9` in both cases today), runs the boundary step, then writes its own lines (`Passed: 4`),
  so the rows keep the source test's order and its wants, `{discovered: 9}` for a started invocation and `{discovered: 1, passed: 1}` for a replaced one.
  The replaced row's step calls `replaceInvocation` with the `trxResults` the source row passes.
  A row with no `boundary` writes its lines alone, as every row of `TestCounters` does today.
- `TestRunTierEndsAVSTestSummaryWithItsInvocation` stays: it is the one test that drives `runTier` over two VSTest invocations, so it fails when `runTier` stops closing a summary between them.

`TestReadResultFiles` has one loop, so the package's test count falls by seven:
three tests and their six `Run` calls become one test and one loop.
And `TestReadResultFiles` and the widened `TestCounters` add under 0.05 s to one `tier0` run.

**ImpactSummary:** Test-only; three tier0 tests fold into one new table and one widened table.
