```yaml
lens: row-validity
outcome: reported
```

Row-validity review: whether each planned row reaches its branch, would fail if the code were wrong, and is admitted by the test-economy rule.

**Findings**

1. **MEDIUM. Card 13 / Card 14 (D1, D6): the window table's rows cannot all become `windowReopens` rows.**
   `windowReopens(past, attached, closed bool)` cannot hold several rows of `TestBattenPreRun_ReopensTheWindowWithNoClientAttached`, yet Card 14 deletes that test, saying "its twelve rows are `windowReopens` rows":
   - `SwitchOff` is the `open_window` setting, which the function does not take.
   - `ClientCheckErrorOpensNone` is a seam error.
   - `FreshStart` has a nil status.
   - `TeardownWithTaskWorktreeGone` and `NoReopenRunsTheReconcileAndOpensNoWindow` assert reconcile counts.
   - `PastCloseWindowWithCloseWindowOffOpens` reads the `close_window` setting.
   Card 14's one window wiring case covers none of these. The switch, the attach-error and the reconcile branches lose their test.
   Evidence: `internal/battencli/reopen_window_test.go:132-144`.

2. **MEDIUM. Card 13 / Card 14 (D6 "a kept test that reaches a refusal asserts its message, way forward included"): the pre-step and pause-hold refusal texts lose their only assertions.**
   `preStepKindOf(stage)` returns only a kind, and `actRefusalKindOf` returns only a kind. The deleted rows assert way-forward text:
   - `DoneSlugIsBootstrap`: "lym batten cleanup --apply", "different slug".
   - `CancelledRecordIsBootstrapNamingTheCancel`: "lym batten cancel", "--remove".
   - `ActRuleWaitIsBootstrap`: "lym batten run some-slug".
   - The hand-over row: "lym adopt some-beam".
   - The cancelled-wait row.
   Card 14's wiring test keeps only the pause and run-lock cases. The texts of `doneSlugRefusal`, `cancelledRunRefusal` and the owned-elsewhere refusal are left with no test.
   Two more pause-hold rows cannot be kind rows at all: "an entry for another slug seeds as today" and the hub-wide scope row. Both depend on pause-scope matching, which happens before `actRefusalKindOf`'s "is a pause cover" boolean.
   Evidence: `internal/battencli/step_test.go:76-140` (rows at :99-139), `internal/battencli/pausehold_test.go:62-75`, `internal/battencli/arm.go:944-947`.

3. **MEDIUM. Card 12 / Card 16 (D1, D5): the run-row classifications are not decided by any Card 12 function.**
   The dobbyflow run-row classifications (waiting, died, none, kept since finish, marked and elsewhere, held, covered by a pause) come from `runfsm.Judge` and the assembly in `dobbyRunViews`. `judgeRun` adds only the mtime-equality loop, which `statusSteady` takes over.
   `TestDobbyReadRules` therefore cannot "carry the classification rows" of `dobbyFlowReadsRunRows`. Card 16 cuts those rows on that claim.
   If they go, D6's lower-package clause needs a named `runfsm` test, plus a test for the `dobbyRunViews` inline rules (`DependencyPending => NoSlot`, `ReachedParent` only when paused). The cards name neither.
   Evidence: `internal/battencli/dobbyreads.go:601-621`.

4. **MEDIUM. Card 12 / Card 16: the parked-slot rule has no direct test anywhere, so cutting it to "dobbyengine's" rule leaves it untested.**
   `countsInHubSlots` takes "parked holding no slot" as a boolean, so its parked rows test nothing of the parked rule. Card 16 cuts the parked hub-slot rows and parked rounds down to one each, saying "the park rule is `dobbyengine.ParkedHoldsNoSlot`'s". No `_test.go` under `internal/` names `ParkedHoldsNoSlot` or `parkedHoldsNoSlot`.
   Evidence: grep over `internal/**/_test.go` returned no file; `internal/dobbyengine/parked.go:49`.

5. **MEDIUM. Card 2 (D1, D6): sleep and pause exclusion are not in the kept stall chain flow.**
   Card 2 says sleep and pause exclusion "are proven by the kept stall chain flow". `TestStallChain_AStallGoesFromItsNudgeAndPiecerToAKnockOff` has two cases, an idle agent and a dead driver, with no sleep, pause or overrun.
   - The overrun subtests `AMachineSleepIsNotTimeAtTheRow`, `APauseIsNotTimeAtTheRow`, `TheRowSightSurvivesARestart` and `TheRowSightSurvivesAPause` then have no holder once the cut card runs.
   - "Kept after a failed computation" is cache behaviour in `daemon.timingMedians`, not something `mediansFresh(computedAt, triedAt, now)` decides.
   Evidence: `internal/dobbyengine/stallchain_test.go:19-107` (grep for sleep, pause and overrun: no hit); `runstall_test.go:540,557,578,592,806`.

6. **MEDIUM. Card 4: the once-per-episode cases cannot be rows of `TestCadenceRules`.**
   `TestCadenceRules` has "one subtest per function" of the card's eight functions. Its rows are said to carry `TestRunNotice_OncePerEpisode`, but that rule is `keepEpisode` and `noticeKey`, which sit under `**Uses:**` with no subtest.
   `TestRunNotice_Conditions` (the `judgeAgents` verdicts) is not carried either. Once the cut runs, the once-per-episode rule depends on Card 8's one pass-flow step.
   Evidence: `internal/dobbyengine#keepEpisode` (runnotice.go:594-623); Card 4's Create list.

7. **LOW. Card 21: the inner-run flow steps need seams the card does not list.**
   - "re-steps a changed binary": `newInnerRunDeps` sets `ReadDecision` but leaves `DriverStrand`, `ChildBuildChanged` and `HandBack` nil. That wiring comes from `restepHarness` / `newRestepHarness`, which is not in Uses.
   - "resumes once on an approval" needs `awaitingStatus` and `pidMarker`.
   - Create's "a cancel during the wait" needs `waitingPrimeLock`.
   - Seed-child's watched-marker row needs `fakeLay`.
   None of these is listed.
   Evidence: `internal/battenshed/innerrun_test.go:152-200` (only `ReadDecision` among the restep and awaiting seams).

8. **LOW. Card 9: loop flow steps 6 and 7 use helpers that neither Card 9's Uses nor Card 7's Move list names.**
   The helpers are `fakeCatchUpDeps` and `handOverRun` (`loop_catchup_test.go`), `goneRig` / `newGoneRig` (`loop_worktreegone_test.go`), and the fake `checkBinary` of the failed re-exec subtest.
   Evidence: exploration map section 7, loop files.

9. **LOW. Card 11 contradicts Card 16 on the catch-up failure kinds.**
   Card 11 says its rows carry "the three failure kinds the empty-object table … map". Card 16 says all three rows map to one kind, a local fetch failure. The cancelled and layout kinds come from `passgate_integration_test.go:129` and `catchupflow_integration_test.go:465-507`, which Card 11 does not cite.
   Evidence: `catchupflow_integration_test.go:443-456` (every row asserts `fabricengine.ErrFetchFailedLocally`).

10. **LOW. Card 21 (test economy): the producer tables repeat existing tests until the cut card runs.**
    `TestWorktreeCreate_Outcomes`, `TestWorktreeTeardown_Outcomes`, `TestLand_Outcomes` and `TestSeedChild_Outcomes` repeat the existing `TestWorktreeCreate_*`, `TestWorktreeTeardown_*`, `TestLand_*` and `TestSeedChild_*` tests. The rule admits a new test only for uncovered behaviour; the case should be rows folded into the existing tests.
    Card 21 relies on the report to delete the old ones, but the redundancy report removes a test only when another covers it. Names the rule: "A new test function or file covers a behaviour no existing test covers."
    Evidence: `create_test.go:88-445`, `teardown_test.go:76-400`, `land_test.go`, `seamchild_test.go:82-595`.

**Tool calls made**
- Grepped the dobbyengine type declarations, `newPassHarness`, `ParkedHoldsNoSlot` and the window-test rows: my context had no type spellings or window rows.
- Read the pause-hold and pre-step test rows and located `battenPreStepUnmarked`: their row contents were not in the exploration.
- Read `arm.go:915-1000` and `dobbyreads.go:597-622`: I needed the pre-step stage mapping and `judgeRun`'s body.
- Grepped tests naming `ParkedHoldsNoSlot`, the `newInnerRunDeps` seams, and sleep/pause in `stallchain_test.go`: needed to confirm coverage claims the cards make.
