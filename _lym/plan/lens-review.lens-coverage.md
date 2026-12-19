```yaml
lens: coverage
outcome: reported
```

Coverage-lens findings:

1. **MEDIUM — D1 (dobbyengine stop and pause stall classification), card 2.** The pause stall rule (`internal/dobbyengine#daemon.readPauseStall`, `pausestall.go:18-38`) and the halt-stall and driver-stall rules of `internal/dobbyengine#daemon.readRunStall` (`knockoff.go:489-539`) are D1 candidates. No card moves them, and no card says they were checked and need no move. Their cases sit only in `TestKnockOffs_StallChase` (pause cases at `knockoff_test.go:461-535`) and in the arbiter and unsettled tests, and no row or flow names them.

2. **MEDIUM — D1 (run-stall thresholds), card 2.** Card 2 says sleep and pause exclusion "are proven by the kept stall chain flow". That flow, `internal/dobbyengine#TestStallChain_AStallGoesFromItsNudgeAndPiecerToAKnockOff`, has only two cases: an idle agent nudged, and a dead driver handed to the piecer. It reaches no overrun, sleep or pause. The overrun subtests `AMachineSleepIsNotTimeAtTheRow`, `APauseIsNotTimeAtTheRow`, `TheRowSightSurvivesARestart`, `TheRowSightSurvivesAPause` and `AChasedStallIsNotReopenedUnchased` (`runstall_test.go:540-778`) get no row and no flow step. The gate and verify thresholds (`daemon.readGateStalls`, `daemon.readVerifyStall`, tested by `TestKnockOffs_GateAndVerifyStalls`, `runstall_test.go:258`) are not carried either.

3. **MEDIUM — D1 and D3 (plan-ahead, hub cap, task limit), cards 3 and 8.** Card 3 says "the pass flow covers the bound's wiring" for plan-ahead. Card 8's pass flow steps are a start, a refused backoff, an account wait, a fast lane, a stall notice and a reminder. None of them is plan-ahead, the hub cap or a task-limit hold. Those branches of `internal/dobbyengine#daemon.startReady` (tested today by `TestStartReady_PlanAhead` at `starts_test.go:1012` and `TestStartReady_HubMaxRuns` at `:86`) reach no planned flow, and plan-ahead reaches no row either.

4. **MEDIUM — D5 and D1 (dobbyflow run-row and park classification), cards 12 and 16.** Card 12 says its rows carry dobbyflow's run rows (waiting, died, none, kept since finish, marked and elsewhere, held, covered by a pause). None of its functions holds those rules:
   - `childDrives`, `countsInHubSlots`, `statusSteady` and `listingCurrent` do not decide them.
   - The rules are the inline rules of `internal/battencli#dobbyRunViews` (`dobbyreads.go:356-520`, for example `DependencyPending => NoSlot` and `ReachedParent` only when paused) together with `keptSince`.

   Card 16 then cuts `dobbyFlowReadsRunRows` to one row and `dobbyFlowParkedSlotRounds` to `ParkedRunsAndAWorkingRun`. That drops `RunsBarredByALockRecordAMarkerOrALlmStep` (`dobbyflow_integration_test.go:570`). Card 12 lists no `childDrives` rows for a lock record, a marker or an LLM step, and no `statusSteady` rows at all. So the rules the dropped rows held end with no test.

5. **MEDIUM — D10, overview `## Shared Decisions`.** No card carries these D10 duties:
   - running a `tier1` call that names the package and no test filter;
   - citing that call's `calls` entry, with its `call_id` and test counts;
   - naming the tasks merged in between (`git-reads-in-process`, `loomcli-pair-beam-git-cut`);
   - the counting rule for hub copies: once per table row, `beamHub` not counted again, and the merge-base count read through `git show`.

   The overview names the figures but neither these steps nor which card or step makes the `tier1` run.

6. **LOW — D5 (catch-up), card 16.** Card 16 keeps only the task-branch row, the one with no `skipGit`, as the hub case of the local-failure kind. The records-branch and tracking-ref rows run with `skipGit` (`catchupflow_integration_test.go:443-456`), which is plausibly a separate fetch path (`FetchRecords` rather than `FetchPairTips`, per `fetchRunForCatchUp`). Card 16 does not check that. If the paths differ, "one hub case per kind mapping" leaves the records path's mapping with no hub case.

7. **LOW — D5 (beamflow), card 16.**
   - The subtests `BeamProjectWhoseParentBeamHasNoPairHereIsRefusedNamingItsCreate` and `MemberOfABeamFlaggedReadyIsRefused` read real modules: `branchOnOrigin`, and `pawlengine.ReadyFor` under its lock. They are the only cases mapping those reads into `beamForkPrecondition`, and dropping both leaves no wiring path of those reads.
   - `TaskOfAGroupingProjectForksFromThePrime` is the only test of `beamForkParent`'s `""` fallback. `internal/boardengine/parentbeam_test.go` covers `ParentBeam` itself, but not battencli's lookup and fallback.

8. **LOW — D1 criterion "no row holds a hand-built … record of another module", card 1.** The rows for "a sleep not counted" must build `[]pauserecord.Interval`. That type is from `internal/pauserecord/sleep.go:53`, `AwakeSince`, and the tick takes it from `current.Sleeps` (`knockoff.go:300`). Card 1's claim that "no row builds another module's record" holds only if an `Interval` counts as a plain value. The card should say so, or map it to a package value.

9. **LOW — D9, card 9 step 2.** Step 2 uses "a record with this pid and its ticks" as the re-exec. A record whose ticks are other than this process's reads as a fresh start (`loop_test.go:481`), and a record with no ticks reads as a re-exec (`:517`). The wording does not say which record makes `ReadsAsReexec` true. If it reads as fresh, step 2 hits `FreshLockWait` and not the re-exec refusal. The deleted subtest `:534`, a no-ticks record under a held lock posting the notice, is not named as held by any step.

10. **LOW — D1 (once per episode), card 4.** Card 4 says its rows carry the `TestRunNotice_OncePerEpisode` cases, but the rule is `keepEpisode`, already pure and listed only under `**Uses:**`. No subtest of `TestCadenceRules` is for it, so those rows have no function to hold them.

11. **LOW — D2 against its criterion, cards 14 and 17.** D2 says battencli's `tier0` `rig_test.go` holds the receiver fake "and beside it only what those tests need". Card 17 step 3 instead moves every remaining fake into `rig_test.go`, `flowrig_integration_test.go` or `testmain_integration_test.go`. Those fakes include `cancelFake`, `fakeOwners`, `fakeReadopt`, `cleanupStubs`, `codeTipCalls`, `heldPanic`, the tier1 `accountResolutionRecorder`, `madeRecorder`, `failedStopRecorder` and `catchUpPushFixture`. Neither card says how it settles the conflict between that decision and the criterion.

12. **LOW — D5 "share one hub copy", card 16.** Card 16 asserts every other flow already shares its copy. `teardownflow` makes three `copyRegistered` copies (`:72`, `:151`, `:200`). The exploration did not confirm that the push-seams test at `:200` needs a fresh one, so the claim is unchecked.

Tool calls:
- `lym stencil list` with greps for `ParentBeam` tests and `AwakeSince`: to find the test-economy stencil and check the `ParentBeam` and sleeps facts my context lacked. The list output came back truncated, and I used the test-economy rule already in my prompt.
- A grep of `internal/boardengine` for `ParentBeam` tests, `AwakeSince`'s module, and the type of `tick.sleeps`: to check findings 7 and 8.
