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
