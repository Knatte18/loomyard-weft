## Batch 01-dobby-chase-rules, attempt 1

A new top-level table test with t.Run trips the card gate's test count budget for internal/dobbyengine.
A rise is now recorded for that package (`lym gate baseline raise`), open until this task's work lands.
piecerTakesStall is false for halt and question stalls, so their first chase carries piecer: false.
Card 2 says overrunBoundOf falls back when "the row is held"; the code falls back when no phase holds the row
(held false), which is what was built.
The narrow tests the new tables cover are still in place for the package's cut card.

Reads:
- `internal/dobbyengine/chaserules.go`: nextChaseMove, stallSkipped and the chaseMove type
- `internal/dobbyengine/stallrules.go`: stopStalls, runStalls, overrunBoundOf, judgeOverrun, mediansFresh and their fact types
- `internal/dobbyengine/knockoff.go` lines 276-660: knockOffs, knockOffRun, coverStall, readRunStall and chaseStall
- `internal/dobbyengine/knockoff_test.go` lines 664-1320: the arbiter, unsettled-halt and chase precedence tables and the start of the chase wait test
- `internal/dobbyengine/runstall_test.go` lines 478-640: the row-overrun bounds, sleep, pause, restart and declared-wait subtests

## Batch 03-dobby-start-rules, attempt 1

The start rules and TestStartRules (rows looped inside one subtest per function) are in startrules.go and startrules_test.go.
The narrow TestStartReady_* tests they cover are still in place for the package's cut card.
admissionOf returns a zero admission for an unchanged refusal; a wait to record is a non-nil admission.wait.
`lym gate test --gate card` for this package took minutes mostly in slot waits and tier0 vet, not in the tests.

Reads:
- `internal/dobbyengine/starts.go` lines 150-320: daemon.startReady, readyReviews, fastLanes and fastLaneFirst
- `internal/dobbyengine/starts.go` lines 540-800: taskLimitHolds, hubCapHolds, admitStart, the account-wait clearing and firstPassExited
- `internal/dobbyengine/starts_test.go` lines 194-500: TestStartReady_RefusalsAndBackoff subtests
- `internal/dobbyengine/starts_test.go` lines 1131-1202: laneProject, memberTask and the fast-lane table

## Batch 04-dobby-cadence-rules, attempt 1

Card 4 rules are in cadencerules.go (TestCadenceRules), card 5 rules in intakerules.go (TestIntakeTriageRules).
Card 5 split handToModule out of handOrPost in module.go, so concludeIntake reads moduleRuns once.
remindOfKnockOffs still checks the age of a due key, since two knock-offs may share one reminder key.
The narrow tests the new tables cover are still in place for the package's cut card.

Reads:
- `internal/dobbyengine/waitreminder.go` lines 50-275: waitReminders, remindOfWaits and remindOfKnockOffs
- `internal/dobbyengine/reportflush.go` lines 51-145: deliversBatched, reportFlush and readReportMark
- `internal/dobbyengine/triageagent.go` lines 165-215: concludeTriageAgent
- `internal/dobbyengine/intake.go` lines 66-130: concludeIntake

## Batch 06-dobby-lock-wait, attempt 1

A test count rise is now recorded for internal/battencli too (`lym gate baseline raise`), open until this task's work lands.
The raise takes the package's import path, not its directory path.
Deps.FreshLockWait exists for the loop flow; lockWait and TestLockWait are in lockwait.go and lockwait_test.go.
The beam land and catch-up rules are in beamcatchuprules.go (TestBeamAndCatchUpRules).

Reads:
- `internal/dobbyengine/loop.go` lines 317-432: reexecLockWait, Run and the start of daemon.run
- `internal/battencli/beamland.go` lines 95-170: beamLandRefusal, beamMembers and beamChildPairs
- `internal/battencli/catchup.go` lines 180-200: catchUpFailure
- `internal/battencli/catchup.go` lines 355-390: fetchRunForCatchUp

## Batch 07-dobby-rig, attempt 1

internal/dobbyengine/rig_test.go holds the shared harnesses and fakes, plus newRig and its options.
Each constructor's seam wiring is now a wireX helper (wireNotices, wireKnockOffs, wireStalls, wireReminders) that the options reuse.
The knock-off LoadConfig now wraps the earlier one instead of replacing it, so options compose.
withKnockOffs wires the piecer too, so a chase or run notice goes to a piecer before the orch.
withIntake runs no first triage: move the clock, tick once, then add notes. A note filed across a clock jump longer than the triage gap bound is held and never listed.
withIntake keeps the pass harness's Tasks (set fake.tasks, not triage.entries).
After restartDobby, set r.intake.d = r.d before calling an intake helper.
withDailyJobs: set teardown.results before a tick that tears down, or the fake panics.

Reads:
- `internal/dobbyengine/rig_test.go` lines 27-190: the rig type, newRig and the withX options

## Batch 08-dobby-pass-flows, attempt 1

New flows: passflow_test.go (card 8) and loopflow_test.go (card 9, with loopLockHold and releaseLoopLockAfterHold).
The stall chain's table is followed by the card 2 method steps; a dobby records a machine sleep only across two of its own ticks,
so tick once after clock.suspend and before restartDobby.
A done run in a rig flow must be listed as landed and past Land, or the landing-notice memory keeps the done-run clear off it.
Card 12 says an LLM step bars a child from driving; the code and dobbyFlowParkedSlotRounds read an LLM step (held run lock)
as driving, so behaviour is unchanged and TestDobbyReadRules follows the code.
driveFacts holds the lock-record and watched-marker answers as one field, watchesNothing, as passWatchesNothing reads them.
The narrow tests the new flows and tables cover, bar the loop subtests card 9 names, are left for the package cut cards.

Reads:
- `internal/dobbyengine/passflow_test.go`: pass flow and intake/triage flow over the rig
- `internal/dobbyengine/loopflow_test.go`: loop flow, daily-jobs flow, awaitDailyJobs
- `internal/dobbyengine/stallchain_test.go` lines 110-215: row-overrun, medians, gate and verify stall steps
- `internal/battencli/dobbyreadrules.go`: childDrives, countsInHubSlots, statusSteady, listingCurrent, runViewFlags
- `internal/battencli/dobbyreads.go` lines 117-190: HubSlots and its lazy facts
- `internal/battencli/dobbyflow_integration_test.go` lines 529-637: parked-slot and child-driving rounds over real locks

## Batch 10-dobby-cut, attempt 2

internal/dobbyengine holds 137 top-level tests after the cut. Attempt 1 left the cut uncommitted and unreported;
attempt 2 checked and committed it. A comment-wrap commit (06dc55499) follows the card commit.
The redundancy report still lists the rule tables, the flows and TestOperatorStepHalt_HoldsTheRunAndNotesTheStepOnce
as removable; the last is in knockoff_relay_test.go, which card 10 does not list, so it stays.
The pattern/ citations of dobbyengine tests all name surviving tests, so no background file changed.
docs/research data files still name deleted tests; they are captured measurements and stay.

Reads:
- `internal/dobbyengine/rig_test.go`: the package's harnesses and fakes

## Batch 13-batten-arm-rules, attempt 1

The rules are in battencli's armrules.go, tabled by TestArmRules; the narrow tests it covers are still in place for the cut card.
actAnswerOf (not declared by the card) holds the verdict mapping, so arm.go could shrink; its ratchet entry is now 1105.
The card gate does not run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet; run it with --tier 0 ./cmd/lym and a -run filter.

Reads:
- `internal/battencli/armrules.go`: the pure pre-run, pre-step and window rules
- `internal/battencli/arm.go` lines 530-700: refuseContinuePass, dobbyRunOf, actAside, refuseByAct
- `internal/battencli/window.go` lines 60-140: reopenWindow, pastOpenWindow and windowClosed
- `internal/battencli/continue_pass_test.go`: continue-pass and resume-parked wired tests
- `internal/battencli/reopen_window_test.go`: root-driven beam and window reopen wired tests
- `internal/battencli/pausehold_test.go` lines 27-161: act verdict wired test

## Batch 14-batten-tier0-rig-wiring, attempt 1

battencli's tier0 rig is rig_test.go (fake, pre-drive and wired receivers, writeStatus, writeBoardHub, intentionallyNil);
inProcessUntilStop and stopEnvelope stay in run_test.go.
wiring_test.go has TestBattenCLI_ActsOnEachMovedRule and local helpers (recordWindow, pauseVerdict, writeDobbyRuns, statusPast).
The narrow tests left in pausehold, continue_pass, predrive, step and reopen_window test files are for the cut card to judge;
their file headers now name only what remains.

Reads:
- `internal/battencli/rig_test.go`: the package's tier0 receivers and arranging helpers
- `internal/battencli/wiring_test.go`: the wiring test, one subtest per rule caller

## Batch 15-batten-flowrig-outliers, attempt 1

flowrig_integration_test.go now holds bareHub, seedBeamFlowBoard and dobbyflow's helpers.
copyHub has no caller left in battencli; card 15 leaves its deletion to the package's cut card.
The four verbs' records-prime refusal is now in taskPairStepNonPrimeRefusal (pairflow), and
deploy_integration_test.go is one serial table.
Card 16 removed assertions; its commit carries the Loosened-Check lines.

Reads:
- `internal/battencli/flowrig_integration_test.go`: the tier1 hub templates, copyHub and the flows' shared helpers

## Batch 17-batten-cut, attempt 1

battencli went from 188 to 166 top-level tests. The report still lists as removable the pure tables, the two
seam guards, and TestBattenCommitStatusDeps_SetBoardStatusWritesTheRunsEntry and
TestStatusPushSpawns_TellTheirLocationAndGateSlug: no other test asserts their rules, so they stay, and are
unit tests of real seams outside D3's table/guard/wiring shape.
D10: the whole-package tier1 call `lym gate test --tier 1 ./internal/battencli` ran after the commit
(1234 discovered, 1234 passed, run 20261219T194814Z-tier1-1452930).
The gate's cold fixer reply mentioned a farm build mismatch on a first run; later gate calls ran on septim and passed.

Reads:
- `internal/battencli/rig_test.go`: the tier0 receivers and the package's tier0 fakes and recorders
- `internal/battencli/flowrig_integration_test.go`: the tier1 hub templates, helpers and recorders
- `internal/battencli/wiring_test.go`: the wiring test, one subtest per rule caller

## Batch 18-shed-innerrun-rules, attempt 1

The farm peer septim runs another lym build and takes no run of this hub, so gate calls were refused
until run with `--host local`.
A test count rise is now recorded for internal/battenshed (`lym gate baseline raise`), for TestInnerRunRules
and TestProducerVerdicts.
The card gate does not run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet; run it with --tier 0 ./cmd/lym.
innerrun.go's ratchet entry is now 1222; respawnCap moved to innerrun_rules.go so the file could shrink.
stopHoldEligibleOf decides the state and readable-stop part only; the episode's first-seen-off mark stays in eligibleStopHold.
The narrow tests the new tables cover are still in place for the package's cut card.

Reads:
- `internal/battenshed/innerrun_rules.go`: the re-step, awaiting, resume-failure, done-wait, respawn and stop-hold rules
- `internal/battenshed/producer_rules.go`: createVerdict and teardownVerdict
- `internal/battenshed/innerrun_halted_test.go` lines 546-672: the binary re-step tests, including the skips that stay in the method
- `internal/battenshed/stophold_test.go` lines 35-310: TestNotice_EligibleStopHold's scenarios
- `internal/battenshed/create_test.go` lines 88-460: the TestWorktreeCreate_* tests
- `internal/battenshed/teardown_test.go` lines 76-420: the TestWorktreeTeardown_* tests

## Batch 20-shed-rig, attempt 1

internal/battenshed/rig_test.go now holds the shared harnesses, fakes and fixtures, unchanged, with their helpers
(lock constants, isStateChange, writeNote). Fakes the card did not list stay where they were, such as
driverStrandScript, configureResumeStop, loopRecord, progressModTime and writeProgress.

Reads:
- `internal/battenshed/rig_test.go`: the package's shared fake clock, per-row harnesses and seam fakes

## Batch 21-shed-flows, attempt 1

The flows are in innerrunflow_test.go and the four producer outcome tables in produceroutcomes_test.go.
landFixture now records pulledWithoutPrime, which TestLand_Outcomes asserts.
TestSeedChild_Outcomes also holds the run-settings rows and the two interrupted-call subtests (fakeLay).
The narrow per-case tests the flows and tables cover are still in place for the package's cut card.
TestRecordAbandonedSession is not covered by the teardown table.

Reads:
- `internal/battenshed/rig_test.go`: the package's shared fake clock, per-row harnesses and seam fakes
- `internal/battenshed/innerrunflow_test.go`: inner-run, failure and notice flows
- `internal/battenshed/produceroutcomes_test.go`: create, teardown, land and seed-child outcome tables

## Batch 22-shed-cut, attempt 1

internal/battenshed went from 123 to 48 top-level tests; TestEntryErrAndCancelErr in internal/shedadapters is
another test of the same name and stays.
D10: the whole-package call `lym gate test --tier 1 ./internal/battenshed` ran after both commits
(378 discovered, 378 passed, log 20261219T204151Z-tier1-2386390).
TestInnerRunFlow gained a dead-driver revive step and TestInnerRun_BinaryChangeRestepsADriverlessGoChild a
hand-back row. The D8 note in docs/research/no-fake-other-modules.md and its README entry is in no card
target here and was not written.

Reads:
- `internal/battenshed/rig_test.go`: the package's shared fake clock, per-row harnesses and seam fakes, waitChild included
- `internal/battenshed/innerrunflow_test.go`: inner-run, failure and notice flows
- `internal/battenshed/produceroutcomes_test.go`: create, teardown, land and seed-child outcome tables

## Batch 23-research-preamble, attempt 1

Card 23 is docs only, so its card gate's own scope is empty and only the tier0 guard tests run.

Reads:
- `docs/research/no-fake-other-modules.md` lines 1-14: the study's yaml preamble with its outcome
- `docs/research/README.md` lines 617-624: the study's index entry under the testing topic
