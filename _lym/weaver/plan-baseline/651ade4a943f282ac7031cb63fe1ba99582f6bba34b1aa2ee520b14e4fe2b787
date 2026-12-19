# Card 11 — gatecli-deletions

**Edit:**
- `.scratch/test-redundancy-test-cut-gate-report.md`
- `internal/gatecli#TestGateLoadRefusal_NamesTheStepAndTheWayForward`

**Delete:**
- `internal/gatecli#TestFrontReplay_NamesALongStdoutOnStderrInsteadOfPrintingIt`
- `internal/gatecli#TestNotePlacement_LogsTheMachineAndCause`
- `internal/gatecli#TestFarmLanguage_ShippedRowsNameAFarmLanguage`
- `internal/gatecli#TestWriteOverlay_HoldsTheReplacementsUnderTheReplaceKey`
- `internal/gatecli#TestNoSeamWayForward_NamesTheRecordTheParentAddsUnderTheGatesTitle`
- `internal/gatecli#TestTestsByPackage_SplitsTheTestsOneSliceToAPackageInFirstSeenOrder`
- `internal/gatecli#TestRunRedFirst_RefusesAMissingGateKeyWithAWayForward`

**Uses:**
- `internal/gatecli#TestReplayStdout`
- `internal/gatecli#TestEnvOverrideLine_NamesOnlyTheTiersValuesOfVariablesTheSessionSetsDifferently`
- `internal/gatecli#TestRunTierNamesEnvThatDiffersFromTheSession`
- `internal/gatecli#TestNewStrandRig_RunnerIsWired`
- `internal/gatecli#TestEmptyTierFailure`
- `internal/gatecli#TestHostBusyShare`

**After:**
- `8-narrow-tier1-steps`
- `9-farm-tier0-tables`

**Intent:** Delete the narrow `internal/gatecli` tests no earlier card removed (D5, D6), working from the redundancy run.

Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/gatecli -out .scratch/test-redundancy-test-cut-gate-report.md` first.
The run rewrites the package's section of that file, which a run at plan time already wrote, and the card judges from what its own run writes.
The file is not committed, and `docs/benchmarks/test-redundancy.md` is not touched.
When the run fails or writes no section, it is run once more; when that fails too, the card deletes only the candidates below,
judged from the plan-time run, and the change description says the card's own run did not complete.
The run at plan time, on the merge base's tests, listed sixteen removable candidates and the "no coverage" list of every out-of-process test;
no earlier card changes the candidates below, so they are this card's candidates, and each is judged against D5:

- Deleted, each on the run's removable list:
  - `TestFrontReplay_NamesALongStdoutOnStderrInsteadOfPrintingIt`: `TestReplayStdout` and `TestFrontReplay_DeliveredMark` cover it, and `TestReplayStdout` asserts the long-stdout naming.
  - `TestNotePlacement_LogsTheMachineAndCause`: it pins a log line only a human reads; the placement it logs is `TestPlacement`'s.
  - `TestFarmLanguage_ShippedRowsNameAFarmLanguage`: it re-checks the language table's shipped rows, a lower package's own answer.
  - `TestWriteOverlay_HoldsTheReplacementsUnderTheReplaceKey`: `TestRedFirstCallRun_…` covers it, and `TestGateRedFirst`'s kept embedded-file case fails if the overlay file breaks.
  - `TestNoSeamWayForward_NamesTheRecordTheParentAddsUnderTheGatesTitle`: a static wording pin.
  - `TestTestsByPackage_SplitsTheTestsOneSliceToAPackageInFirstSeenOrder`: `TestRedFirstCallRun_…` covers it, and `TestGateRedFirst`'s kept case `AChangedTestDoesNotRunUnderItsNameInAnotherTargetPackage` asserts the per-package split.
- Deleted by hand, outside the removable list:
  - `TestRunRedFirst_RefusesAMissingGateKeyWithAWayForward`: it asserts only the fixed text "--gate names no gate key", "way forward:" and "pass --gate".
- `TestGateLoadRefusal_NamesTheStepAndTheWayForward` keeps its rows.
  Each row keeps what Go fills into the refusal (the directory `/x`, the error's own text `boom` or `slots: below 1`, and `gateslot.RoleClause`) and the `wantLoadErr` check,
  and one phrase per branch that names the way forward `gateLoadRefusal` chooses for that step:
  `run "lym config gate" in a git worktree`, `re-run the same command`, `take the step it names` and `run "lym fabric reconcile"`, each on the rows of its branch.
  Its other fixed phrases go, since only the way-forward choice tells one branch from another.
- Kept, with the reason:
  - `TestJudgeRedFirst_ReadsTheRunsExitCodeAndFailureReport`: the judging table D2 keeps.
  - `TestKindRegistries_CoverEveryDeclaredKind`: the registry check `PATTERN-language-table` names.
  - `TestWriteRecord_TwoCallsOfOneProcessKeepEachRunsRecordAndLog`: it guards the run record against one call overwriting another's.
  - `TestScanGuards_AWholeScopeKeepsTheWatchedGuardTestsItsChangesLeaveAlone`, a row of `TestCardPackageReach` since card 8,
    `TestWriteNewRun_RecordsTheCallersRole`, `TestDetachRun_Claim`, `TestTreeBoundServesAsksInTheOrderTheyWereMade`, `TestConfinedShellsGetTheGatesVariables`:
    each asserts an outcome its covering tests do not (a whole scope's watched guards, the caller's role in the run record, the claim of a run, the order of heavy-tree asks, the gate's variables in a confined shell).
  - `TestEnvOverrideLine_…` holds the env-override rule, and `TestRunTierNamesEnvThatDiffersFromTheSession` (`tier1`) the wiring `runTier` keeps:
    it alone asserts the line on stderr and in the run log and that the session's value reaches neither.
  - `TestRunTierEndsAVSTestSummaryWithItsInvocation`: the one test that drives `runTier` over two VSTest invocations.
  - `TestNewStrandRig_RunnerIsWired`, in `strandrig_test.go`: the run lists it as no candidate, so a block it covers no other test covers.
  - `TestEmptyTierFailure` and `TestHostBusyShare`: each is already the table of its concern, thirteen and six rows, and no row is a one-assert test D4 folds.
  - The `//testtiming:keep` tests `TestJudgeDotnetRedFirst_…` and `TestWithTimeoutMin`, whose reasons still hold.

A run on the tree as this card finds it that lists another candidate leaves it as it is, and the change description names it as a candidate the cut kept.
Every helper, wrapper and fixture nothing reads after these deletions goes in the same card.
The package's count falls by seven.

**ImpactSummary:** Test-only; seven tests go and one keeps its rows with fewer assertions; no production code changes.
