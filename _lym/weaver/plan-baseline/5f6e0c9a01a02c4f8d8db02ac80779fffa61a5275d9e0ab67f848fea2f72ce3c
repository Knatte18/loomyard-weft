# Card 13 — reportengine-tables

**Create:**
- `plan:internal/reportengine#computeCase` -> `type computeCase struct`
- `plan:internal/reportengine#TestCompute` -> `func TestCompute(t *testing.T)`
- `plan:internal/reportengine#repairCases` -> `func repairCases() []computeCase`
- `plan:internal/reportengine#fullRunCases` -> `func fullRunCases() []computeCase`
- `plan:internal/reportengine#wakeCases` -> `func wakeCases() []computeCase`
- `plan:internal/reportengine#weekCases` -> `func weekCases() []computeCase`
- `plan:internal/reportengine#selectionCases` -> `func selectionCases() []computeCase`
- `plan:internal/reportengine#landingCases` -> `func landingCases() []computeCase`
- `plan:internal/reportengine#TestArchivedRecords` -> `func TestArchivedRecords(t *testing.T)`
- `plan:internal/reportengine#TestReportReads` -> `func TestReportReads(t *testing.T)`

**Edit:**
- `internal/reportengine#TestComputeCost`
- `internal/reportengine#TestComputeFixers`
- `internal/reportengine#TestLandingJoiner_HoldsNoParsedBoard`

**Delete:**
- `internal/reportengine#TestCompute_RepairsAndRounds`
- `internal/reportengine#TestCompute_FullRunCounts`
- `internal/reportengine#TestCompute_WakesAndStops`
- `internal/reportengine#TestCompute_Weeks`
- `internal/reportengine#TestCompute_SelectsRuns`
- `internal/reportengine#TestCompute_Landings`
- `internal/reportengine#TestReadSegments_CodeSubdirAndItsArchivedGeneration`
- `internal/reportengine#TestComputeCostSplitsSpendByRoleAndModel`
- `internal/reportengine#TestComputeCostByDayAndModel`
- `internal/reportengine#TestComputeCostPerRun`
- `internal/reportengine#TestComputeSlugFixers`
- `internal/reportengine#TestParentReviewRoundNumber`
- `internal/reportengine#TestParseParentReviewRound`
- `internal/reportengine#TestParseAlignmentAttempt`
- `internal/reportengine#TestCompute_ReadsBattenStatusesOnlyOverEachRunsSpan`
- `internal/reportengine#TestCompute_ReadsEachBoardCommitOnceFromTheWindowOn`
- `internal/reportengine#TestComputeTiming_WalksTheRecordsBranchOnce`

**Uses:**
- `internal/reportengine/doc.go`

**After:**
- `12-reportengine-rig`

**Intent:** Fold `internal/reportengine`'s narrow `tier0` tests into one table per concern over the rig (D4). Production code does not change.

- **Convergence report.** `TestCompute`, `tier0`, in a new file `internal/reportengine/report_test.go`, is the one table over `Compute`.
  `computeCase` holds a row's `name`, its `Options` and its `world`, a `func(w *world)` that builds the world and returns the row's check over the report.
  The one loop builds the world, calls `Compute`, fails on its error and runs the check.
  The rows stay in the files that hold them today, one function per concern, and `TestCompute` concatenates them:
  `repairCases` and `fullRunCases` in `rounds_test.go`, `wakeCases` in `wakes_test.go`, `weekCases` in `weeks_test.go`,
  `selectionCases` in `runs_test.go` and `landingCases` in `landings_test.go`.
  Each function keeps its source test's table and turns every entry into a `computeCase` whose check holds that test's loop assertions, so no row or assertion goes.
  `TestReadSegments_CodeSubdirAndItsArchivedGeneration` becomes a row of `repairCases`, its `code` segment, `keptFiles()` and `accepted` outcome included;
  the redundancy run lists it as removable, covered by that table.
  `fullRunCases` is one row with every check of `TestCompute_FullRunCounts`.
- **Cost.** `TestComputeCost` is the one cost test. Its row struct gains `live []string` and an optional `check func(t *testing.T, got CostReport)`;
  a row with a `check` runs it in place of the cells and findings assertions.
  The split by role and model, the figures by day and model, and the figures per run become such rows, each with every assertion of its source test;
  the split's three groups are a plain loop inside its check.
- **Fixers.** `TestComputeFixers` becomes a two-row table: its own case over `ComputeFixers`, and `TestComputeSlugFixers`'s case over `ComputeSlugFixers`, a row giving its world and its check.
- **Archived records.** `TestArchivedRecords`, `tier0`, in `archivedrecords_test.go`, is one table with one loop over the three decoders, a row giving its name and its check of `parentReviewRoundNumber`, `parseParentReviewRound` or `parseAlignmentAttempt`;
  it holds every row and subtest of the three tests, the undecodable-file errors included.
- **Reads.** `TestReportReads`, `tier0`, in `runs_test.go`, is one table with one loop of the reads each report makes, over the fake's counters:
  the runs report reads a batten status only over each run's span (`pathReads`, the `Log` walks' `Since`, path prefix and first-parent flag);
  the landings report reads each board commit once from the window on (`board.fileReads`, `board.logQueries`);
  the timing report walks the records branch once (one path-prefixed `Log` query).
  Every assertion of the three tests is a row's check, their wanted landings, runs and snapshot lengths included.
  `TestLandingJoiner_HoldsNoParsedBoard` keeps its `//testtiming:keep` marker; its reason names `TestReportReads` in place of `TestComputeTiming_WalksTheRecordsBranchOnce` (D8).

The package's count falls by twenty-five, counting top-level tests and literal `Run` calls, and the new tables add under 0.05 s to one `tier0` run.

**ImpactSummary:** Test-only in `internal/reportengine`; its `Compute`, decoder and read-count tests become three tables, and the cost and fixer tests one table each.
