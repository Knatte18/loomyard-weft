# Card 16 — batten-flow-cut

**Edit:**
- `internal/battencli#TestBeamFlow_GuardForksAndLandingPrerequisitesHoldOverADirtyPrime`
- `internal/battencli#TestBeamFlow_ParentsVerbsAndNoticesFollowTheBeam`
- `internal/battencli#TestHubCatchUpFlow_NamesTheBranchOrRefWhoseObjectIsEmpty`
- `internal/battencli#dobbyFlowHubSlotRows`
- `internal/battencli#TestTeardownFlow_ResumesEveryHaltedRemovalOfOnePair`
- `internal/battencli#TestWiredTeardown_RemovesTheBenchPairsBeforeTheTaskPair`
- `internal/battencli#TestBattenRun_RefusesWhatItMustThenCreatesSeedsRunsLandsAndTearsDownATask`
- `internal/battencli#taskPairStepNonPrimeRefusal`
- `internal/battencli#TestRunDeploy_WritesTheLogAndReportsExitCodeAndTimeout`
- `pattern/PATTERN-pair-remote.md`

**Delete:**
- `internal/battencli#TestCommandRunners_DropTheStrand`

**Uses:**
- `internal/battencli#TestBeamForkPrecondition`
- `internal/battencli#TestBeamLandRefusal`
- `internal/battencli#TestTeardownRefusal_RecordsRemedyNamesCommitRecordsNeverForce`
- `internal/battencli#TestTaskPair_ServesEverySeamAndRowThenTearsDownOnAResumedRun`
- `internal/battencli#TestBattenReadoptFlowWalksOnePairThroughEveryReadoption`
- `plan:internal/battencli#TestBeamAndCatchUpRules`
- `plan:internal/battencli#TestDobbyReadRules`

**After:**
- `11-batten-beam-catchup-rules`
- `12-batten-dobby-read-rules`
- `15-batten-flowrig-outliers`

**Intent:**
Cut `internal/battencli`'s `tier1` flows to the subtests a row or a lower package does not cover (D5), and make `deploy_integration_test.go` one table (D4).
Every cut names below what covers it; a kept step that reaches a refusal keeps asserting its message and way forward.

- `TestBeamFlow_GuardForksAndLandingPrerequisitesHoldOverADirtyPrime` loses `MemberResumedOverACompletePairWhileItsBeamHoldsLosesThePair`, which only asserts the member hold refusal, `TestMemberHoldRefusal`'s judge;
  `MemberWhoseBeamHoldsAfterItsPairIsMadeLosesThePair` keeps that refusal's wiring with its lock counts and the pair's removal.
  One subtest per wiring path stays (D5):
  `BeamProjectWhoseParentBeamHasNoPairHereIsRefusedNamingItsCreate` is the one path of the `branchOnOrigin` read into `beamForkPrecondition`,
  `MemberOfABeamFlaggedReadyIsRefused` the one path of the `pawlengine.ReadyFor` read under its lock,
  `TaskOfAGroupingProjectForksFromThePrime` the one test of `beamForkParent`'s lookup and its fallback to the prime,
  and `BeamWithMembersIsRefusedNamingEachOpenEntry` the one path of the beam land refusal over a real hub, its member filter now a row of card 11.
- `TestBeamFlow_ParentsVerbsAndNoticesFollowTheBeam` loses `ResolveBattenPrimeAdmitsThePrimeAndAMarkedBeamAndRefusesAPair` (the non-prime refusal, whose wiring `taskPairStepNonPrimeRefusal` keeps) and `BeamHeldByItsLandingNamesTheLandingAndItsParent` (the beam land refusal's text, `TestBeamLandRefusal`).
- `TestHubCatchUpFlow_NamesTheBranchOrRefWhoseObjectIsEmpty` keeps one row per fetch path:
  the task branch tip, the row that runs git (`FetchPairTips`), and the records branch tip, a `skipGit` row (`FetchRecords`).
  It loses the tracking-ref row, a second `skipGit` row whose local-failure kind is a row of card 11 and whose ref name is `internal/fabricengine`'s wording.
  The table's in-loop `copyRegistered` goes from three copies to two; a row cannot share a copy, since an empty loose object poisons the hub's store (`catchupflow_integration_test.go:407`).
- `dobbyFlowHubSlotRows` loses the rows `countsInHubSlots` holds and keeps one of them, another dobby's run counting, as the read over the hub;
  it keeps the three parked rows and the Bolt file's cap, whose rules are the park rule and the config read, which no row of card 12 holds.
  `dobbyFlowReadsRunRows` and `dobbyFlowParkedSlotRounds` stay whole: their rows map the hub's files, locks and marks into `runfsm.Judge` and `dobbyengine.ParkedHoldsNoSlot`, and no test of either package names the park rule (card 12).
- `TestTeardownFlow_ResumesEveryHaltedRemovalOfOnePair` keeps, in each phase, the assertion that battencli wired the call and acted on its result: the error names `lym batten run <slug>`, and the refused deletion names the retry.
  It drops the re-checks of `internal/fabricengine` and `internal/pairteardown` effects: the `ErrArchiveFailed` wrap (`TestRemove_ArchivesTheRecordsTipAndTearsThePairDown` in `internal/fabricengine`), the archive tag on the remote and the remote branch still standing.
- `TestWiredTeardown_RemovesTheBenchPairsBeforeTheTaskPair` keeps the `Stuck` then `Done` outcomes and the reason naming the bench pairs; it drops the assertions that both pairs still stand (`TestRemoveBenchPairs` in `internal/pairteardown`).
- `TestBattenReadoptFlowWalksOnePairThroughEveryReadoption` stays as it is: its restore step's branch lines `branch <records> <tag>` and `branch <task> <parent>` are the way forward of a kept refusal, and only this flow proves the real archive tag's name restores the pair.
- The refusal from the wrong worktree is asserted in one flow: `TestBattenRun_RefusesWhatItMustThenCreatesSeedsRunsLandsAndTearsDownATask` loses `TheFourVerbsRefuseFromTheRecordsPrimeAndSeedNothingThere`,
  and `taskPairStepNonPrimeRefusal` runs the same verbs from the records prime too, asserting its "records sibling" refusal and that nothing is seeded there.
  `pattern/PATTERN-pair-remote.md:205` cites that subtest for the `RequireDrivableWorktree` rule ahead of the name check; the citation is pointed at `taskPairStepNonPrimeRefusal`'s records-prime step of `TestTaskPair_ServesEverySeamAndRowThenTearsDownOnAResumedRun`. No PATTERN entry line changes.
- `deploy_integration_test.go` becomes one table: `TestCommandRunners_DropTheStrand`'s case becomes a row of `TestRunDeploy_WritesTheLogAndReportsExitCodeAndTimeout`, and the test is deleted; the file stays `tier1`.

A `grep -rn` for each deleted test and subtest name over `pattern/` and the package's `.go` files finds any citation, which is pointed at the row or flow that now holds the rule.

A flow shares one hub copy across its steps wherever a step does not need a fresh one.
Beyond the catch-up table, each other copy belongs to a top-level test whose steps share it already; the teardown tests each tear their own pair down, so their copies stay, and no other copy goes.
The cut lowers the package's `tier1` git calls and the D10 count of hub copies.

**ImpactSummary:** test-only, `tier1`: seven flow tests and one dobbyflow step lose subtests, rows or assertions a row or a lower-package test covers; one deploy test folds into its sibling table, and one background citation moves to the kept step.
