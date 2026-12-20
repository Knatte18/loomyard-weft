## Batch 01-cmd-wiring-table, attempt 1

cmd/lym after card 1: 11665 test lines and 97 top-level tests, against 11782 and 112 before.
Change description, cmd/lym list: each folded test's rule is now a row of TestRootWiring under the check of its area;
the other redundancy candidates, TestCLITree_EveryCommand (cited by PATTERN-cli-cobra, D6) and
TestCLIForm_EveryCommand (//lym:only marker, D6), are kept.
The redundancy report is in .scratch/test-redundancy-test-cut-cli-misc.md.

Reads:
- `cmd/lym/main_test.go` lines 40-72: TestRootWiring and its row table

## Batch 02-drift-rig, attempt 1

driftengine's before-cut redundancy report was taken before any test of the package changed;
it is the internal/driftengine section of .scratch/test-redundancy-test-cut-cli-misc.md (stderr: "redundancy: internal/driftengine (48 tests)").
The rig is commitstore_test.go (tier0: store, per-verb fixtures, tree writers, readers, config seeders) and capturerig_test.go (!windows, spawning tests).
Card 2 did not list gateLoopSeats, fakeChair and newAskingJudge, so they stay in verify_test.go and the rig calls gateLoopSeats from there;
the constants and vars the fixtures use (keyValuePattern, verifyBaseline, darnRows, testRunDirRel and the like) also stay in their test files.
A cut that empties one of those test files has to move what the rig still uses.
`lym loom lint-comments` refuses a header line of 120 characters or more.

Reads:
- `internal/driftengine/commitstore_test.go` lines 139-545: requireOneRecordsCommit and the baseline, recapture, check and expect fixtures with their methods
- `internal/driftengine/commitstore_test.go` lines 542-900: verifyFixture, newVerifyFixture and its methods
- `internal/driftengine/commitstore_test.go` lines 900-1240: judgeFixture, spawnFixture, tree writers and readers, config seeders
- `internal/driftengine/capturerig_test.go`: captureFixture, newCompareFixture, eventually, readFile, slotFree, holdLock
- `internal/driftengine/verify_test.go` lines 20-135: fakeChair, gateLoopSeats and the vars and constants the verify fixture uses

## Batch 03-drift-step-rules, attempt 1

internal/driftengine after card 6: 10875 test lines and 41 top-level tests, against 11144 and 48 before.
tier1 git calls and processes are not measured here.
Card 6 removed about 130 lines, under its estimate of 300: the other large tests are each the only holder of their rules.
TestLoosenedTrailerLines, TestNextQueueWait and TestJudgeChange are listed by the redundancy report and kept,
since each holds cases no other test asserts.
Change description, internal/driftengine list (deleted test: where its rule is now held):
- TestDriftVerify_ParentAgreementCarriedWhileAsking: TestDriftVerify rows on the judge table's gate entries (satisfied answer, key off with no ask, no parent seat, key off with a held ask)
- TestDriftVerify_RunAgentCapsTheParentAskByTheRunsStart: TestDriftVerify row "the ask's deadline is capped to the judge run's start plus its timeout less the margin"
- TestCaptureCurrent: the TestRunCapture rows that set current
- TestFailedCaptureError: the failed-state assertions of outcomeCase in TestRunCapture
- TestLoadConfig_ShippedJudgeKeys: TestLoadConfig row "template defaults"
- TestConfigSpec_SetNestedKeys, TestConfigSpec_SetWholeSteps: TestLoadConfig's --set subtest
- TestJudgeAskLimit: the TestDriftVerify cap row, and its ask-again rows for the no-limit case
Loosened-Check trailers are on the card 5 commit.
Board note filed in project test-cut: E4, driftcli-repeats-engine-cases.
Card 3's own gate reported the test-count budget (269 against 266); it cleared from card 4 on and no baseline was raised.
A card gate can start a cold fixer that edits and leaves the edit uncommitted (long comment lines, one nil halt row): check the diff before committing.

Reads:
- `internal/driftengine/verify_test.go` lines 140-270: verifyCase and verifyPass, the row driver and TestDriftVerify's row groups
- `internal/driftengine/commitstore_test.go` lines 130-160: requireRecordsCommits, the one records-commit counter

## Batch 07-farm-rig, attempt 1

farmserve's shared helpers now live in rig_test.go (connect-and-lease, untagged) and rig_linux_test.go (run-lease and polling).
serve_test.go, provision_test.go and ramroot_integration_linux_test.go are in package farmserve, so no `farmserve.` qualifier.
leasedSession, tarOf, strayingSleep, ownPID, exists and the check functions stay in runsession_integration_linux_test.go; rig_linux_test.go's readMarker calls exists.

Reads:
- `lymnet/farmserve/rig_test.go`: connect helpers (pipeDial, caller, options, storeOnly, waitRecorder), connection helpers (callerPair, connectionOn, policies, receiveEach) and update helpers (awaited, updaterIn)
- `lymnet/farmserve/rig_linux_test.go`: sessionDeadline, commandRequest, scriptRunner, waitUntil, lease and run helpers, heldSleep

## Batch 08-farm-update-rules, attempt 1

Cards 8 and 9 added subtest tables, which raised farmserve's declared test count past the merge base (248 against 243 after card 8).
`lym gate baseline raise github.com/Knatte18/lymnet/farmserve` was run with its reason; card 15's cut should bring the count down.
The pure rules are in lymnet/farmserve/updaterules.go and provisionrule.go; their tables are subtests named
AReportJudgedAnew (TestACallerOfAnotherBuildIsGrantedNoRun), WhenAKeptOffRefusalEnds and TheRefusalOfAProvisionStart
(TestBeginProvisionRefusesWhatItCannotMeet), and the loop at the end of TestBeginRefusesWhileTheFarmDrains.

Reads:
- `lymnet/farmserve/connection_test.go` lines 312-500: TestBeginProvisionRefusesWhatItCannotMeet: connection rows, the two rule tables, the kept-off end and second-Provision cases
- `lymnet/farmserve/update_test.go` lines 56-250: TestACallerOfAnotherBuildIsGrantedNoRun with the judgeReport rows and its live-connection cases

## Batch 10-farm-root-rules, attempt 2

Card 12 followed the answerer's decision "No test seam for a granted or waited lease through farmserve's Run in tier0":
card 15 keeps the granted and waited lease tests of connection_test.go, TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads included,
and counts no test needing a granted or waited lease as covered by TestRun.
TestRun's new rows drive a hub over hubSession, sessionCaller and runInBackground in serve_test.go.
The farm on septim refused this hub's lym build during card 12, so its gate and the batch gate ran with --host local.

Reads:
- `lymnet/farmserve/serve_test.go` lines 30-445: hubSession helpers and TestRun's flow rows: admission, kept-off, lease refusals, unheld run start, updates, drain
- `lymnet/farmserve/rig_test.go`: connect helpers: pipeDial, caller, options, storeOnly, connectionOn, kitPolicy
- `lymnet/farmserve/connection_test.go` lines 60-513: admit, waited-lease, run and provision cases that TestRun overlaps in part
- `lymnet/farmserve/update_test.go` lines 56-412: other-build, release push, broken update, pending update and drain cases
- `lymnet/farmserve/scheduler_test.go` lines 99-200: TestScheduler's pressureFacts, weighFacts and busyFacts tables
- `lymnet/farmserve/exitcodes_test.go`: TestModeExitCodes over serveExitFacts and probeExitFacts

## Batch 13-farm-run-session-flow, attempt 1

lymnet/farmserve after card 15: 10326 test lines and 92 top-level tests, against 10334 and 94 before.
Card 15 removed 471 lines, under its floor of 500: the remaining tests are each the only holder of their rules or are kept by name.
Change description, lymnet/farmserve list: the deleted tests and what holds each rule are in the card 15 commit message,
with Loosened-Check trailers on the card 14 and card 15 commits.
TestACallerWhoseUpdateTheFarmCannotReceiveIsClosedWhenTheRetrySpanPasses is kept although the card names it as covered by TestRun:
TestRun does not reach an update the farm cannot receive.
The farm rig's connectedServer is gone; startFarm in rig_linux_test.go replaces it.
A card gate can start a cold fixer that rewraps a comment and leaves it uncommitted: check the diff before committing.

Reads:
- `lymnet/farmserve/rig_linux_test.go`: farm server start, lease, run, refusal and wait helpers of the run-session flow
- `lymnet/farmserve/runsession_integration_linux_test.go` lines 186-500: TestRunSession, the tier1 flow with the listener socket rows

## Batch 16-orch-rig, attempt 1

orchengine's before-cut redundancy report was taken before any test of the package changed;
it is the internal/orchengine section of .scratch/test-redundancy-test-cut-cli-misc.md (stderr: "redundancy: internal/orchengine (142 tests)").
The rig is watcher_test.go (watchEnv, its options and the moved helpers) with fakecreel_test.go; testPaths stays in state_test.go.
The options withCompaction and withSoftTrigger rebuild the watcher, which drops the restarts withRestarts wires: apply withRestarts last.
stoppedAtUsageLimit takes no argument: to state a reset time, set e.s.limits before calling it, as limitedWatchEnv now does.
That is why limitedWatchEnv is not a one-line wrapper.
A card gate started a cold fixer that committed its own comment rewrap with a grammar slip and a dropped detail; read its diff.

Reads:
- `internal/orchengine/watcher_test.go` lines 224-290: watchEnv fields and newWatchEnv
- `internal/orchengine/watcher_test.go` lines 478-715: the four options, restartStrand, stopOnLimit and the compaction, pause and refusal helpers

## Batch 17-orch-trigger-table, attempt 1

internal/orchengine after card 20: 7692 test lines and 100 top-level tests, against 8102 and 142 before; it has no tier1 cost.
Change description, internal/orchengine list (deleted test: where its rule is now held) is in the card 20 commit message, card 17's eleven included, with Loosened-Check trailers on that commit.
Card 20 added one unplanned top-level test, TestWatcher_SoftDefer, which folds the soft defer tests.
TestWatcher_HookDeliveredPointerIsSkippedAndAnythingElseIsTyped is keep-marked and stays apart from the compact pointer table.
TestWatcher_RestartFlow is not parallel, since its rows capture the logger output, and carries the refused-resume keep reason.
A card gate can start a cold fixer that edits and leaves the edit uncommitted: check the diff before committing.

Reads:
- `internal/orchengine/watcher_test.go` lines 224-720: the watcher rig: watchEnv, its options and drive helpers

## Batch 21-orchcli-rigs, attempt 1

Card 21 is committed as 39793105c: internal/orchcli has harness_test.go (tier0 start harness and verb runner) and rig_integration_test.go (creel daemons, mail readers, writeBeamAutonomy, refusalCase).
The parent merged main afterwards (dba83750a), which brought in the internal/orchcli cost baseline the card gate had failed on; the card gate then passed.
main also changes internal/orchcli/watch.go in that merge.
orchcli's before-cut redundancy report is the internal/orchcli section of .scratch/test-redundancy-test-cut-cli-misc.md (stderr: "redundancy: internal/orchcli (80 tests)"), taken before any test of the package changed and before the merge.
A card gate can start a cold fixer that rewraps comments and leaves them uncommitted: check the diff before committing.

Reads:
- `internal/orchcli/harness_test.go`: newTestCLI, runVerb, fakeStrands, request helpers, startHarness with its fakes and envelope helpers
- `internal/orchcli/rig_integration_test.go`: startCreelDaemon, startHubOrchDaemon, postedMails, undeliveredEntries, writeBeamAutonomy, refusalCase

## Batch 22-orchcli-rules, attempt 1

The farm on septim refuses this hub's lym build (farm eb04cb4e8217, hub 5853f43432d0), so the gates ran with --host local.
The internal/orchcli test-count baseline was raised (162 at the merge base) ahead of card 23; card 25's cut should bring the count down.
TestStart_Flow's fresh row lists no strand, so it asserts an empty remote-control name: no name can be formed in tier0 without a git hub.
The name "neve::tst:orch" is asserted on the resume row, which lists a dead tst:orch strand.
TestStart_Flow writes its own start and restart stencils, so it pins no shipped prompt wording, and it covers no SourceLastHandoff launch.
Its refusal row holds the foreign-owner case only, not the other rows of TestStart_Refusals or TestStart_ArchivesBeforeRefusingAForeignOwner.
The remote-control strand rows are the StrandChoice subtest of TestStart_LaunchPassesAndMarksRemoteControl.

Reads:
- `internal/orchcli/choices_test.go`: TestOrchChoices: the hold step, notice hub, hub entry and autonomy stamp rows
- `internal/orchcli/start_test.go` lines 197-320: TestStart_Flow: the fresh, resume and foreign-owner rows and what each asserts
- `internal/orchcli/harness_test.go` lines 266-414: startHarness, newStartHarness and run/runWith

## Batch 24-orchcli-beam-flows, attempt 1

internal/orchcli after card 25: test lines 7180 before commit "25: orchcli-cut (fix)" (which adds rows to TestUnderOwnHold) and 72 top-level tests, against 7502 and 80 before.
Change description, internal/orchcli list: deleted test and holder are in the "25: orchcli-cut" commit message, card 24's included;
its TestUnderOwnHold Loosened-Check line is replaced by the one in "25: orchcli-cut (fix)".
Possible product bug, sent to the parent and left unfixed: an unlisted beam orch strand is addressed as <shortname>:orch (start.go orchStrandFullName).
BeamUp on a real hub starts tmux, so TestOrchInBeam drives beamUp over wireCLI with the process seams faked.
beamcli's before-cut redundancy report is in .scratch/test-redundancy-test-cut-cli-misc.md (stderr: "redundancy: internal/beamcli (75 tests)"), which now holds only that package's section if no splice kept the others.
Cards 29 to 33: the rig is internal/beamcli/hubtemplates_integration_test.go.
The farm on septim refused this hub's lym build partway through, so later gates ran with --host local.
A card gate can start a cold fixer that rewraps comments and leaves them uncommitted: check the diff before committing.

Reads:
- `internal/beamcli/hubtemplates_integration_test.go`: the tier1 rig: hub templates, creel daemon, prime orch, mail readers and hub file helpers
- `internal/orchcli/harness_test.go`: the tier0 start harness, verb runner and fakes
- `internal/orchcli/rig_integration_test.go`: creel daemons, mail readers, writeBeamAutonomy, refusalCase

## Batch 27-beam-dobby-rules, attempt 1

The pure rules are in internal/beamcli/dobbyrules.go and their one tier0 table is TestDobbyRules in dobbyrules_test.go.
TestDobbyRules put internal/beamcli past its test count (124 against 122), and the baseline was raised; card 33's cut should bring it down.
internal/beamcli/dobbydeps.go is now 1123 lines, the value in fileLengthRatchet.
A card gate can start a cold fixer that rewrites a comment and raises a baseline, leaving the edit uncommitted: check the diff before committing.

Reads:
- `internal/beamcli/dobbyrules.go`: noteTriaged, filingRunInFlight, ownerArchiveSlug, landedPairReason, leftoverRequest, isTaskPair, statusWorktrees and their fact structs
- `internal/beamcli/dobbyrules_test.go`: TestDobbyRules: one row per case of each rule, for judging what a tier1 test still has to hold

## Batch 28-beam-land-rules, attempt 1

The pure landing rules are in internal/beamcli/landrules.go (heldSlugsOf, parentUnmergedOf, pushBeamRefusal); their one tier0 table is TestLandRules in landrules_test.go.
The closures in hubLandDeps only call them, so card 31's landing deps flow still needs one wiring row per seam.
The farm on septim refuses this hub's lym build, so the batch gate passed with --host local.
The refused farm call started a cold fixer, which changed nothing.

Reads:
- `internal/beamcli/deps.go` lines 131-520: hubLandDeps: its beam helpers and the HeldSlugs, PushBeam and ParentUnmerged closures
- `internal/beamcli/landrules.go`: heldSlugFacts, parentTipFacts, pushBeamFacts and the three pure landing rules

## Batch 29-beam-cli-flow, attempt 1

Card 29: internal/beamcli/cli_integration_test.go (package beamcli_test) holds TestCLI_EachVerbReachesItsOwnRefusal.
It keeps every case of the four deleted files as a row, the start and stop rows first because they assert an unreconciled hub.
For card 33's list, the four deleted tests are each held by rows of that flow.

Reads:
- `internal/beamcli/cli_integration_test.go`: the tier1 refusal flow over the BeamHub and TaskHub templates, one row per verb case

## Batch 30-beam-tick-flow, attempt 1

Card 30: TestHubDobbyDeps_TickFlow (internal/beamcli/dobbydeps_integration_test.go) holds the five deleted tests and TestHubDobbyDeps_RunLinesGoOutThroughTheRelay as subtests.
Its run-settings step uses task1 as the beam on the task hub, where the deleted test used beam b.
orchMailHub is deleted from the rig: the flow starts the prime orch only after its no-daemon tenting case, and nothing else used it.
creel takes mail for a program only after it has posted or read, so the flow has the Slack relay read once before the reminder posts.
Card 31: TestHubLandDeps_Flow (deps_integration_test.go) holds the five deps tests and TestHubDobbyDeps_LandingSeamsOverOneRig.
It resets the conflicting and lost-landing commits between steps so the dobby can still land the beam.
A card gate can start a cold fixer that leaves its edit uncommitted: check the diff and run gofmt -l before committing.

Reads:
- `internal/beamcli/dobbydeps_integration_test.go`: TestHubDobbyDeps_TickFlow and the package's other tier1 dobby tests
- `internal/beamcli/deps_integration_test.go`: TestHubLandDeps_Flow, the landing seams flow over landingHub
- `internal/beamcli/hubtemplates_integration_test.go`: the tier1 rig: hub templates, creel daemon, prime orch, mail readers and hub file helpers

## Batch 32-beam-teardown-flow, attempt 1

D7 after figures, from `lym gate test --wait --tier 1 --no-carry --host local` over the six packages, which passed on neve
with each tier1 latest.measured at 2026-12-20T08:34:28+01:00, taken after commit 91235a3d4. Test lines, top-level tests,
tier1 git calls / processes (before -> after):
cmd/lym 11782 -> 11661, 112 -> 98, 568/582 -> 484/498.
internal/driftengine 11144 -> 10875, 48 -> 41, 0/0 -> 0/0.
lymnet/farmserve 10334 -> 10326, 94 -> 91, no tier1 cost row (the network module's test main measures none).
internal/orchengine 8102 -> 7692, 142 -> 100, no tier1 cost: it holds no tier1 test, and its row reads zero.
internal/orchcli 7502 -> 7204, 80 -> 71, 883/885 -> 514/516.
internal/beamcli 8027 -> 7722, 75 -> 59, 1856/1857 -> 1235/1236.
Any later change to the six packages, a review fixer's included, makes these stale: repeat the call after the last one.
Card 33 removed 91 test lines, under its estimate of 100; the package is under both before figures and no kept test was deleted.
The beamcli change-description list and its Loosened-Check line are in the "33: beam-cut" commit message.
That call also gave a budget notice on cmd/lym's CPU seconds, which the gate marked unconfirmed (busy host) and no finding.

Reads:
- `internal/beamcli/dobbyleftover_integration_test.go`: TestTeardownFlow: leftover pair teardown and owner archive over one beam hub
- `internal/beamcli/hubtemplates_integration_test.go`: the tier1 rig, writeBoardFile and setConfigHome included
