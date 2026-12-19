# Card 7 — reedengine-strand-lifecycle-flow

**Create:**
- `internal/reedengine/strandflow_integration_test.go`
- `plan:internal/reedengine#TestStrandLifecycle_RealTmux` -> `func TestStrandLifecycle_RealTmux(t *testing.T)`
- `plan:internal/reedengine#TestStrandLifecycleSerial_RealTmux` -> `func TestStrandLifecycleSerial_RealTmux(t *testing.T)`

**Delete:**
- `internal/reedengine/strand_integration_test.go`
- `internal/reedengine/spawn_integration_test.go`
- `internal/reedengine/launchscript_integration_test.go`
- `internal/reedengine/naming_integration_test.go`
- `internal/reedengine/endsession_integration_test.go`
- `internal/reedengine/switch_integration_test.go`
- `internal/reedengine/strandops_integration_test.go`
- `internal/reedengine/panememory_integration_test.go`
- `internal/reedengine/paste_integration_test.go`
- `internal/reedengine/revive_integration_test.go`
- `internal/reedengine/status_integration_test.go`
- `internal/reedengine/namerepair_integration_test.go`
- `internal/reedengine/ensuresession_integration_test.go`
- `internal/reedengine#TestRemoveStrand_SoleStrandEmptiesSessionSucceeds`
- `internal/reedengine#TestStatus_ReportsSegmentColor`
- `internal/reedengine#TestEnsureServerAndSession_RevivalTrigger`

**Uses:**
- `internal/reedengine#newSharedServerEngine`
- `internal/reedengine#newColdScratchEngine`
- `internal/reedengine#newIntegrationEngine`
- `internal/reedengine#waitUntil`
- `internal/reedengine#scrubProbeEnv`

**After:**
- `2-reedengine-shell-window-fix-table`
- `3-reedengine-strands-window-table`
- `4-reedengine-recorded-session-stages`
- `5-reedengine-pure-rule-rows`
- `6-reedengine-tier2-rig`

**Intent:**
D5's family 1, strand lifecycle, as one broad tier2 test in the new file `internal/reedengine/strandflow_integration_test.go`, which is tier2.
`TestStrandLifecycle_RealTmux` opens with `tiergate.Require(t, 2)` and `t.Parallel`, carries a doc comment listing its scenarios,
and runs one named parallel subtest per folded test, following `internal/fabricengine/broadflows_test.go`'s shape.
It takes in every test of the deleted files and the three deleted members:
up, add with `--if-absent` and `Unless`, the dead-holder name reclaim, pane resolution, remove and the sole strand, paste-submit,
spawn and its reap before the split target, the launch script, naming, end session, switch, strand ops, the pane memory scope,
status, retiring marks, name repair, revival after a server kill and the revival trigger.

Each top-level test goes to one subtest of `TestStrandLifecycle_RealTmux`, except the one named for the serial companion:

- `strand_integration_test.go`: `TestAddStrand_IfAbsent_NoOps`, `TestAddStrand_IfAbsent_RelaunchesAShellOnlyPane`,
  `TestAddStrandUnless_DormantStrandSkips`, `TestAddStrand_ReclaimsADeadHoldersName`, `TestResolvePaneInThisSessionLocked`
  and `TestRemoveStrand_NeverKillsAPaneOutsideThisSession`.
- `spawn_integration_test.go`: `TestLaunchStrandLocked_ReapsUntrackedPanesBeforeChoosingASplitTarget`,
  `TestLaunchStrandLocked_SkipsTheRedundantReEnumerationWhenNothingIsReaped` and `TestStatus_NeverReportsAStrandLiveOnAPaneAnotherOwnerClaims`.
- `launchscript_integration_test.go`: `TestLaunchScript_SourcedScriptRunsInThePaneShellScope`.
- `naming_integration_test.go`: `TestNaming_StrandNameReachesTheTitleAndEnvOfARealPane`.
- `endsession_integration_test.go`: `TestEndSessionByName`.
- `switch_integration_test.go`: `TestSwitchClient_StepsAClientFromItsOwnSessionInIDOrderAndWraps`.
- `strandops_integration_test.go`: `TestStrandOps_RealTmux`.
- `panememory_integration_test.go`: `TestAddStrand_ThePaneRunsInAScopeHeldToTheTemplatesMemoryCap`.
- `paste_integration_test.go`: `TestPasteSubmit_DeliversTextAndLeavesTheBufferStackAlone`.
- `revive_integration_test.go`: `TestRevive_RestartedServerKeepsSpawnOrder`.
- `status_integration_test.go`: `TestStatus_NoSessionWrapsErrNoSession` and `TestMarkRetiring_RoundTripsThroughStateAndStatus`.
- `namerepair_integration_test.go`: `TestRepairNames_OnRealPanes` and `TestWatchNames_RepairedAnswerChoosesTheNextWait`.
- `ensuresession_integration_test.go`: `TestEnsureSession_BootedTrueOnColdSessionFalseOnWarm`, to the serial companion.
- The three deleted members: `TestRemoveStrand_SoleStrandEmptiesSessionSucceeds`, `TestStatus_ReportsSegmentColor` and `TestEnsureServerAndSession_RevivalTrigger`.

- `TestAddStrand_ReclaimsADeadHoldersName` becomes a subtest and holds the dead-holder name reclaim as a kept flow (D2's exception, D5).
- `TestRemoveStrand_SoleStrandEmptiesSessionSucceeds` becomes a subtest on a key of its own (it boots its own server today),
  and gains a step that adds a strand after the removal and asserts that strand live after a reconciling `Status` (D5).
  That step is what card 19's deletion of reedcli's `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand` relies on (D7).
- `TestEnsureSession_BootedTrueOnColdSessionFalseOnWarm` sets `scrubProbeEnv` with `t.Setenv`,
  so it becomes the one subtest of `TestStrandLifecycleSerial_RealTmux`, which calls no `t.Parallel` and names that variable in its doc comment (D5).
- A subtest taken from a file built only on Linux (`switch_integration_test.go`, `namerepair_integration_test.go`)
  or never on Windows (`launchscript_integration_test.go`, `naming_integration_test.go`) skips with `t.Skip` on the platforms its file's constraint left out,
  read from `runtime.GOOS`, since the new file carries no build constraint.

Each subtest keeps its server source unless D4's sharing rules let it move:
a subtest on `tmuxkit.PackageServer` today stays there;
one on a key of its own moves to `PackageServer` only when it names its own sessions, kills no server,
asserts nothing about the server's whole session or client set, and boots reed with the one shared config;
otherwise it keeps its own key, registered through `tmuxkit.KillOnCleanup`.
A helper only a deleted file used moves into the new file with its test.
Where a D2 table row (cards 2 to 5) decides what a folded case asserts, the case is deleted instead (D5, D7);
every other assertion of every deleted test is kept in its subtest.
No deleted test carries `//testtiming:keep`.

**ImpactSummary:** test-only; thirteen tier2 files and three tier2 members of reedengine fold into one family file with one serial companion, no production code changes.

**Commit:** 7: reedengine: fold the strand tier2 tests into one lifecycle flow
