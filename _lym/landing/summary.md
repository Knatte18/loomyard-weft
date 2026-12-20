# Cut gatecli and reportengine tests to rule tables and broad flows

The tests of `internal/gatecli` and `internal/reportengine` are cut the way the fabric engine's were:
pure rules in table tests, one shared rig per package, a few broad flows,
and no narrow tests that those cover, that re-check a lower package or that pin wording.
The aim is less test code with no rule left untested.

What gates and reports do is meant to be unchanged.
The one production change moves two `gatecli` decisions into `internal/gatecore` as pure functions,
`DecideSharedType` and `DecideFilteredShare` in `tiershare.go`.
Their table, `TestDecideFilteredShare`, is a new top-level test, and `gatecore`'s test-count baseline is raised for it.
`internal/reportengine` has no production change.

## Figures

| `internal/gatecli` | before | after |
|---|---|---|
| test lines | 25301 | 24731 |
| top-level tests, `TestMain` left out | 205 | 169 |
| tier1 git calls | 2846 | 2774 |
| tier1 processes | 3140 | 3062 |

| `internal/reportengine` | before | after |
|---|---|---|
| test lines | 6294 | 6254 |
| top-level tests, `TestMain` left out | 29 | 15 |
| tier1 git calls and processes | none | none |

Both `gatecli` cost measurements ran on one machine and skipped 3 tests each.
The after measurement predates the flow step for an uncommitted edit, so it leaves out that step's cost.
`internal/reportengine` has no tier1 test before or after.

## Where the deleted tests' rules went

`internal/gatecli`, by the test or table that now holds each rule:

- `TestCallRefusals`: `TestTmuxTierRefusal`, `TestRefusesRunAgentCall`,
  `TestCappedCall_LeavesAnUnrefusedTmuxTierCallToTheInProcessRun`, `TestGateTest_RefusesBeforeResolvingTheHub`.
- `TestReadResultFiles`: `TestReadTRXResults`, `TestReadJUnitResults`.
- `TestCounters`: `TestVSTestCounterInvocationClosesAnOpenSummary`.
- Steps of `TestGateTest_LiveFlowsOverOneHub`: `TestGateTest_UnsetDirFollowsTheAnchor`, `TestGateRunner`,
  `TestGateCardVerify`, `TestExitCodeOf`, `TestFailureReport_ReadsARealRepository`, `TestRunTierStrayFiles`,
  `TestRunInvocationsCoveredTierShares`, `TestBuildWorktree_AnswersWhetherTheWorktreeAsItStandsBuilds`.
- A step of `TestGateTest_DetachedRun_FrontLifeCycle`: `TestGateTest_DetachedRun_OutsideAHub`.
- `TestCardPackageReach`: `TestCardDependents_UnlistableModuleKeepsTheCardsPackagesAndSaysSo`,
  `TestImportersOf_NamesThePackagesWhoseBuildOrTestsImportTheChange`, both `TestScanGuards_*` tests.
- `TestPlacement`: the `TestPlaceTier_*`, `TestPlaceRun_*` and `TestPlaced_*` tests.
- `TestListener`: the `TestListenerLeaserFarm_*` tests, `TestRereadListenerConfig`, `TestListenerDrainCause`.
- `TestPeerLinkFlows`: `TestPeerLinkDecidesWhichRunsReachAFarm`, `TestAnOwnUserRunnerTakesRunsOverThePeerLink`.
- `TestReplayStdout` and `TestFrontReplay_DeliveredMark`:
  `TestFrontReplay_NamesALongStdoutOnStderrInsteadOfPrintingIt`.
- `TestRedFirstCallRun_JudgesTheTierRunsOfTheChangedTestsOnTheBase` and `TestGateRedFirst`:
  `TestWriteOverlay_HoldsTheReplacementsUnderTheReplaceKey`,
  `TestTestsByPackage_SplitsTheTestsOneSliceToAPackageInFirstSeenOrder`.

Gone with no replacement:

- Wording pins: `TestNoSeamWayForward_NamesTheRecordTheParentAddsUnderTheGatesTitle`,
  `TestRunRedFirst_RefusesAMissingGateKeyWithAWayForward`, `TestNotePlacement_LogsTheMachineAndCause`.
- A lower package's own answer: `TestFarmLanguage_ShippedRowsNameAFarmLanguage`.

Within the peer-link test, four subtests are gone.
The peer choices they asserted are rows of `TestChoosePeer` in `lymnet/farmcore`,
and the causes `gatecli` fills in are rows of `TestFarmBar`;
the no-approval subtest asserted fixed text only.
The resource-shortage row of `TestFallbacksOverAScriptedFarm` is gone:
`TestFarmRerunCause` holds its decision and the crash rows reach the same local rerun.
`TestFarmPair` gains a case: a destination user that is neither root nor the farm user is refused.

`internal/reportengine`:

- `TestCompute`: the `TestCompute_*` tests of repairs, full-run counts, wakes, weeks, run selection and landings,
  and `TestReadSegments_CodeSubdirAndItsArchivedGeneration`.
- `TestComputeCost`: the three other `TestComputeCost*` tests.
- `TestComputeFixers`: `TestComputeSlugFixers`.
- `TestArchivedRecords`: `TestParentReviewRoundNumber`, `TestParseParentReviewRound`, `TestParseAlignmentAttempt`.
- `TestReportReads`: the two read-count `TestCompute_Reads*` tests and `TestComputeTiming_WalksTheRecordsBranchOnce`.

One `TestComputeTiming` row that repeated another's branch and outcome is folded into it.

## To check by hand

- Assertions removed with no other test holding them as tightly, and no measurement behind the removal:
  - the printed narrowed line of a marked call with explicit targets;
  - the way-forward words of the no-approval peer case, and the recorded shortage of the farm shortage row;
  - fixed phrases of the `gateLoadRefusal` refusals;
  - in the two markdown render tests, the heading order, the title, the empty report's "no data" and the
    "- sleep: " prefix.
- A pass must not be recorded as green when the worktree gets an uncommitted edit during the run.
  A step of `TestGateTest_ScopeFlows` in `internal/gatecli/scopes_integration_test.go` now tests this.
  Check that it stands in for the removed `TestGreenRunRecordPass` row.
- The last full local tier1 run of `internal/gatecli`, which includes the live farm and .NET flows, came before the
  final small fixes to one flow step, one test field, comments and constant declarations.
  It passed with 3 tests skipped, whose names were not recorded.
- `main` has since changed `internal/gatecli`'s farm placement code and tests.
  Expect conflicts, notably in `farmchoice_test.go` and `farm_test.go`;
  new placement tests there belong as rows of `TestPlacement` or `TestListener`.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
