# Card 13 — reportengine-tables

**Create:**
- `plan:internal/reportengine#TestComputeCostBreakdowns` -> `func TestComputeCostBreakdowns(t *testing.T)`
- `plan:internal/reportengine#TestArchivedRecords` -> `func TestArchivedRecords(t *testing.T)`
- `plan:internal/reportengine#TestCompute_ReadsEachSourceOnce` -> `func TestCompute_ReadsEachSourceOnce(t *testing.T)`

**Edit:**
- `internal/reportengine#TestComputeFixers`
- `internal/reportengine#TestCompute_RepairsAndRounds`
- `internal/reportengine#TestLandingJoiner_HoldsNoParsedBoard`

**Delete:**
- `internal/reportengine#TestComputeCostSplitsSpendByRoleAndModel`
- `internal/reportengine#TestComputeCostByDayAndModel`
- `internal/reportengine#TestComputeCostPerRun`
- `internal/reportengine#TestComputeSlugFixers`
- `internal/reportengine#TestParentReviewRoundNumber`
- `internal/reportengine#TestParseParentReviewRound`
- `internal/reportengine#TestParseAlignmentAttempt`
- `internal/reportengine#TestReadSegments_CodeSubdirAndItsArchivedGeneration`
- `internal/reportengine#TestCompute_FullRunCounts`
- `internal/reportengine#TestCompute_ReadsBattenStatusesOnlyOverEachRunsSpan`
- `internal/reportengine#TestCompute_ReadsEachBoardCommitOnceFromTheWindowOn`
- `internal/reportengine#TestComputeTiming_WalksTheRecordsBranchOnce`

**After:**
- `12-reportengine-rig`

**Intent:** Fold `internal/reportengine`'s narrow `tier0` tests into one table per concern over the rig (D4). Production code does not change.

- **Cost.** `TestComputeCostBreakdowns`, `tier0`, in `cost_test.go`, takes the three cost tests beside `TestComputeCost`, which asserts `Cells` and `Findings` and stays:
  a row each for the split by role and model, the figures by day and model, and the figures per run, each building its world and checking the report fields its test checked.
- **Fixers.** `TestComputeFixers` becomes a two-row table: its own case over `ComputeFixers`, and `TestComputeSlugFixers`'s case over `ComputeSlugFixers`, a row giving its world and its check.
  The count stays at two, one test and its loop.
- **Archived records.** `TestArchivedRecords`, `tier0`, in `archivedrecords_test.go`, is one table over the three decoders, a row naming `parentReviewRoundNumber`, `parseParentReviewRound` or `parseAlignmentAttempt` with its input and want;
  it holds every row and subtest of the three tests, the undecodable-file errors included.
- **Rounds.** `TestReadSegments_CodeSubdirAndItsArchivedGeneration` becomes a row of `TestCompute_RepairsAndRounds`, its `code` segment, `keptFiles()` and `accepted` outcome included;
  the redundancy run lists it as removable, covered by that table.
  `TestCompute_FullRunCounts` becomes a row of `TestCompute_RepairsAndRounds` over its `fullRun` world, wanting the round figures: arbiter, llm, decisions, drive, segments and findings.
  Its wake, pause, ping, alignment, stop and failure totals are figures `TestCompute_WakesAndStops`'s rows assert per kind over the same `fullRun` builder, so the row does not repeat them.
- **Reads.** `TestCompute_ReadsEachSourceOnce`, `tier0`, in `runs_test.go`, is one table of the reads each report makes, over the fake's counters:
  the runs report reads a batten status only over each run's span (`pathReads`, the `Log` walks' `Since`, path prefix and first-parent flag);
  the landings report reads each board commit once from the window on (`board.fileReads`, `board.logQueries`);
  the timing report walks the records branch once (one path-prefixed `Log` query).
  Every assertion of the three tests is a row's check, their wanted landings, runs and snapshot lengths included.
  `TestLandingJoiner_HoldsNoParsedBoard` keeps its `//testtiming:keep` marker; its reason names `TestCompute_ReadsEachSourceOnce` in place of `TestComputeTiming_WalksTheRecordsBranchOnce` (D8).

The card deletes twelve top-level tests and creates three, so the package's count falls by nine top-level tests and their subtests, and the three new tables add under 0.05 s to one `tier0` run.

**ImpactSummary:** Test-only in `internal/reportengine`; twelve tests fold into three new tables and two widened ones.
