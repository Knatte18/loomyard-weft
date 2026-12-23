---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_recheck_test.go:74
    summary: "The new subtest \"a landing that ends in an error frees the lock\" ends before the parent lock is taken, so it passes even when an errored landing keeps the lock."
    fix: "In that subtest make fx.fz.deps.Reconcile count its calls: return fabriclayout.OriginReport{}, nil on the first call, and on the second call read fx.deps.Lock.Store.Read(\"main\"), record whether the record is found, and return the \"ls-remote failed\" error. After the Call assert that the second call ran and found the lock held, then keep the error check and requireNoLock. The first call is the owner check of mergeUnlocked with no lock, the second is the one landUnderLock makes under it. Unverified, since no test was run: that the test then fails when the deferred guard.release in landUnderLock is removed."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/landingshed/finalize_gate_test.go#TestFinalize_GateAndFixer
    summary: "Three writes of the fixer attempt record lost their only tests: an escalate takes its turn back, a session that fails to start takes its charge back, and a fixed end clears the pending fix review. The board entry's fifth risk, a record written wrong, keeps such tests."
    fix: "Extend existing subtests, add no top-level test. (a) In \"an escalate halts with nothing landed, and the resume keeps the entry's baseline\", after the first requireHaltNoLanding, read fx.attempts(t) and assert Spent 0 and Halt \"\". (b) Add a field startErr error to fakeFixerSeats in fixerrun_test.go that Run returns before any turn for a session that is not a fix review. Turn \"a fix review session that fails to start returns a transient error and lands nothing\" into two rows, the fix review and the fixer, both with an error wrapping shuttleengine.ErrNotStarted; for the fixer row also assert that the attempt record on disk has Spent 0. (c) In aheadalign_test.go#TestRunAheadAlign add a subtest that seeds FixerAttempts{Entry: 1, Spent: 1}, sets seats.startErr, and asserts shedengine.TransientAgentStart and a record that still has Spent 1. (d) In \"a resume with a fix review's findings pending runs the fixer on them over a passing gate\" set fx.fz.guard = newParentGuard(fx.deps), so the run frees the lock and reads the record again in a second pass; the existing check for one fixer session then fails when FixReview is not cleared. Unverified, since no test was run: that each assertion fails once the write it covers is removed from fixerrun.go, aheadalign.go or runFixer in finalize.go."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/landingshed/verifygate_test.go#TestVerifyGate_PassesOnlyATreeTheVerifyPassed
    summary: "No test holds any longer that a failed verify which writes no landing failure record, such as a timeout, removes the record an earlier failure left, so a fixer can be handed a stale failure. The checks of the record's kind and of what the trace is asked for went too."
    fix: "In TestVerifyGate_PassesOnlyATreeTheVerifyPassed set f.gate.recorder = &failureRecorder{head: func() (string, error) { return \"h1\", nil }}, create f.paths.Dir, and seed a stale record with verifytree.WriteLandingFailure(f.paths, verifytree.LandingFailure{Kind: verifytree.FailureKind(\"finalize\"), LogPath: \"/stale/verify.log\"}) before the check. Add a row field wantRecord, true for TestFailureThatRepeats and FailureOutsideAnyTest alone. For every row with wantErr false, assert that verifytree.ReadLandingFailure(f.paths) finds a record exactly when wantRecord is true, and that a found one has Kind finalize and a LogPath other than the stale one. In finalize_verify_test.go#TestFinalizeVerify_FailureRecord let the traceFailure closure fail the test when its log differs from tt.log or its head is empty. Unverified, since no test was run: that the TimedOut row fails when the g.clearFailure() call in recordFailure in verifygate.go is removed."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/landingshed/finalize_gate_test.go:289
    summary: "The kept copies of the fixer and fix review reports are tracked run records, and no test holds any longer that a landing writes them. The change description lists their loss as intended, against the board entry's fifth risk."
    fix: "In the subtest \"a fix over the caps goes to the fix review, and each rejection goes back to the fixer until the rounds run out\", after the attempt record check, read the directory filepath.Join(fx.deps.KeptDir, lymdirs.KeptLandingFixerDirName) and assert that it holds exactly Finalize-e1-fix-review-1.md, Finalize-e1-fix-review-2.md, Finalize-e1-fixer-1.md and Finalize-e1-fixer-2.md; the fixture already sets KeptDir. In _lym/landing/summary.md drop \"and the copy of its report that is kept\" from the list of what is removed with nothing in its place. Unverified, since no test was run: that the assertion fails when either keepLandingReport call, in fixerrun.go or fixreview.go, is removed."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/landingshed/finalize_recheck_test.go#TestFinalize_LockRecheckAndLanding
    summary: "Finalize's halt of a paused parent lock wait, which also spends the pause, has no test through Finalize any longer. The board entry's second addition asks for a kept test of the same refusal through the same verb before such a deletion."
    fix: "Add a subtest to TestFinalize_LockRecheckAndLanding. Take the lock for another run with fx.deps.Lock.Store.TryAcquire(\"main\", parentlock.Owner{Slug: \"other\", Pair: \"/p/other\", RunID: \"r9\", PID: 111, StartTime: \"t1\"}). Set fx.fz.deps.PushSkipped = true, so the pause meets the first lock wait. Set fx.deps.Lock.PauseRequested to answer true and fx.deps.Lock.Sleep to return an error, so a missed pause fails instead of waiting, then set fx.fz.guard = newParentGuard(fx.deps). Assert outcome shedengine.Stuck, ptr.Halt and ptr.ClearPauseAfter true, and no parent-side merge. Do not use requireHalt, since this reason does not open with LandingStopPrefix. In _lym/landing/summary.md drop the halt of a paused lock wait from the list of what is removed with nothing in its place. Unverified, since no test was run: that the subtest fails when the ErrPaused case of lockEnding in stuck.go is removed."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/landingshed/finalize_gate_test.go:462
    summary: "No test holds any longer that Finalize halts an escalate with EscalateStopPrefix when Deps.EscalateJudgedFirst is set. The kept tests build that reason by hand, so a run that must first record a decision could be handed back as a plain landing stop unseen."
    fix: "In the subtest \"an escalate halts with nothing landed, and the resume keeps the entry's baseline\", after the first call's assertions and before fx.head is set to h5, set fx.fz.deps.EscalateJudgedFirst = true and call again. Assert outcome shedengine.Stuck, ptr.Halt true, EscalateHalt(finalizeName, ptr.Reason) true, HandsBack(finalizeName, ptr.Reason) false and no parent-side merge, then set the field back to false. The gate still fails and the scripted turn still writes the escalate report, so the second call reaches the same end. Unverified, since no test was run: that the assertion fails when runFixer in finalize.go passes false to haltRow."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/landingshed/finalize_preverify_test.go#TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock
    summary: "The row of a run that another run's batch lands during its pre-verify was deleted, and nothing else reaches landedWhilePreVerifying. Without that check a fixer runs on a landed run and its commits are lost behind the landing. The trailer says the hub flow covers it, but no hub phase read gates while another run holds the lock."
    fix: "Add the row back to the table as \"a failure of a run landed during the gate runs no fixer\", with a field landedDuringGate, gates failing and wantLockAtVerify false. For it set fx.fz.deps.Queue to a landingqueue.Store in t.TempDir() for branch main whose Alive answers true, RecordsHead to answer records-head and IsAncestor to answer true for land1 alone. In onVerify call queue.SetOutcome(\"me\", landingqueue.OutcomeLanded, \"land1\"). In place of requireLanded assert outcome Done, no parent-side merge, fx.sessionRoles() empty and no landing failure record. The deleted row at the review base has this setup. Unverified, since no test was run: that the row fails when landedWhilePreVerifying always answers false."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:24
    summary: "Several Loosened-Check trailers of a2ad9497b leave out removed checks or name a cover that does not exist, and the change description does not name those removals either."
    fix: "Put corrected Loosened-Check trailers on the fix commit, since the old commit is not amended, and add each removal not restored by another finding to the section \"What is removed with nothing in its place\" of _lym/landing/summary.md. Cover these. TestFixerRun_Outcomes: a fixed end, an escalate, a dirty tree with a turn left, a turn past fixer_timeout_min, an unparseable report, the over-budget halt, the three remote moves that are no push, a failed task head read, and the failed starts. TestFinalize_GateAndFixer: the parent that moved during a gate, operator acceptance moving the baseline, the fixer in the retry after a merge-in-required error, a rejection answered and then approved, and the escalate prefix. TestFinalizeVerify_FailureRecord: the record's kind and the arguments of the trace. TestRunAheadAlign: the failed start. TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock: the failure fixed before the lock and the parent moved during the gate, whose cause is not the hub flow, since a stale pre-verify is gated again under the lock. TestGuardedRows_PausedLockWaitHalts: its cover is the subtest F5 adds, not the freed lock. Then recount the test lines with wc -l and update the figure 11403."
  - id: F9
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/landingshed/fixerrun_test.go#TestFixerRun_Outcomes
    summary: "The 25 Loosened-Check trailers of the range give reasons in words and no measured cause, which the rubric asks for, while the board entry itself asks for these removals."
    fix: "Leave the removals in place and defer this finding to the run's parent. The board entry asks for the cut by a rule about risks, so no measurement reachable from the branch names a cause. The parent accepts the worded reasons or rules otherwise. The checks named in F2 to F7 are not part of this deferral."
  - id: F10
    severity: LOW
    class: scope
    origin: handler
    location: internal/landingshed/fixerrun_test.go:134
    summary: "The IsAncestor fake now ignores its arguments, so a swapped ancestry query, which would let a push made during the fixer session pass unseen, no longer fails a test."
    fix: "In newFixerRunFixture make the seam answer as git would for a remote that moved ahead of the task head: IsAncestor: func(sha, _ string) (bool, error) { return sha == \"head-1\", fx.ancestorErr }. The row \"a remote tip that moved during the session to a commit the task head lacks\" then still ends pushed for IsAncestor(remote-2, head-1), and fails when the arguments are swapped. Change the fixture's comment to say the task head is an ancestor of the moved remote tip and holds no commit the remote tip moves to. Unverified, since no test was run: that the swapped call fails the row."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/no-fake-other-modules/loom-landing.md:101
    summary: "The shedfake.MergeShuttle row now lists finalize_*_test.go, autorun_test.go and premerge_test.go, but only finalize_integration_test.go uses that stand-in in the package."
    fix: "In the shedfake.MergeShuttle row list `finalize_integration_test.go` alone in the test file column. The other files use shedfake.RequireOutcome, which is an assertion helper."
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:45
    summary: "Two kept tests of finalize_unlocked_test.go, TestFinalize_LockFreePassMergesTheUpstreamTipOfAnAheadParent and TestFinalize_LockFreePassStops, are neither on D3's kept list nor named in the change description with a risk."
    fix: "In the section \"What stays, and the risk it guards\" add both names to the wrong-push group: they hold that a parent ahead of its upstream, a run origin has ended and a failed read of owed landings stop the landing before any merge into the parent."
  - id: F13
    severity: NIT
    class: consistency
    origin: handler
    location: internal/landingshed/finalize_preverify_test.go:36
    summary: "Three doc comments on test functions were rewritten, while the comment rules give a test function none."
    fix: "Delete the doc comments above TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock in finalize_preverify_test.go, TestFinalize_MergesWithNoLockAndGatesUnderTheLock in finalize_unlocked_test.go and TestFinalize_NarrowsTheGateToTheDiff in verifygate_integration_test.go. Leave the doc comments the diff did not change."
---

The production change is right: `runQueueUpkeep` keeps the order, the error texts and the nil-queue answer, and its comment gives the reason for the order.
The figures for lines and top-level tests match a count of both trees, and the git process count matches the gate report's tier 1 row.
The main weakness is the board entry's fifth risk: several checks that a record or a halt is written right went with nothing in their place.
The review rests on reading and tracing the code; no test or gate was run.

### [MEDIUM] The new lock test never takes the lock
**Location:** `internal/landingshed/finalize_recheck_test.go:74`
**Issue:** `Deps.Reconcile` fails on every call.
`Call` runs `mergeUnlocked` before `landUnderLock`, and its `ownerChecks` calls the reconcile with no lock held (`finalize.go`, `finalize_owner.go`).
The call ends there, so `requireNoLock` looks at a lock nobody took.
The change description's claim that the test checks a freed lock after an error is therefore untrue.
The deleted row in `guardedrows_test.go` had the same gap.

### [MEDIUM] Attempt record writes lost their tests
**Location:** `internal/landingshed/finalize_gate_test.go#TestFinalize_GateAndFixer`
**Issue:** `fixerrun.go` takes a turn back for an escalate and restores the record when the session does not start, and `runFixer` clears `FixReview` after a fixed end.
`RunAheadAlign` restores its own record the same way.
The deleted cases asserted each of these.
In the kept escalate subtest the cap is 2, so a turn wrongly kept as spent still leaves one for the resume, and the run lands.
The kept subtest of pending findings holds no lock, so it never reads the record again after the fixer.

### [MEDIUM] A stale landing failure record can survive unseen
**Location:** `internal/landingshed/verifygate_test.go#TestVerifyGate_PassesOnlyATreeTheVerifyPassed`
**Issue:** `recordFailure` removes an earlier record when the new failure writes none, and `failureRecordPath` hands whatever record stands to the fixer.
The deleted row of a timed-out failure held that removal.
`requireLanded` checks the record is gone only after a pass, which another call clears.
`TestFinalizeVerify_FailureRecord` no longer checks the kind or what the trace is asked for.

### [MEDIUM] Kept landing reports are no longer tested
**Location:** `internal/landingshed/finalize_gate_test.go:289`
**Issue:** `pattern/PATTERN-run-records.md` names the landing fixer and fix review reports as tracked records.
The deleted cases of `TestFixerRun_Outcomes` held that each turn's report is copied and that no copy replaces another.
No remaining test in `internal/landingshed` reads those copies, and the only other test that names the writer calls it to seed a file.

### [MEDIUM] The halt of a paused lock wait has no test through Finalize
**Location:** `internal/landingshed/finalize_recheck_test.go#TestFinalize_LockRecheckAndLanding`
**Issue:** `lockEnding` in `stuck.go` turns `ErrPaused` into a halt that spends the pause.
`TestGuardedRows_PausedLockWaitHalts` alone drove that through `Finalize.Call`.
The tests of `internal/parentlock` hold only that the wait returns `ErrPaused`.

### [MEDIUM] The escalate prefix has no test through Finalize
**Location:** `internal/landingshed/finalize_gate_test.go:462`
**Issue:** `haltReason` picks `EscalateStopPrefix` or `LandingStopPrefix` from `EscalateJudgedFirst`, and the driver reads the prefix to decide who settles the stop.
`TestHandsBack` and the tests in `internal/loomcli` and `internal/battencli` build the reason from the constant.
`wiring_darn_test.go` checks only that the setting is wired.

### [MEDIUM] A run landed during its pre-verify has no test
**Location:** `internal/landingshed/finalize_preverify_test.go#TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock`
**Issue:** `landedWhilePreVerifying` keeps a fixer from working on a run that has landed, and its own comment says the fixer's commits would be dropped behind the landing.
The deleted row was the only case that reached it with a landed entry.
The pull request phase of the hub flow was not read; the batch, bisection, lone landing and failed removal phases set up no other lock holder.

### [MEDIUM] Trailers and description leave out removed checks
**Location:** `_lym/landing/summary.md:24`
**Issue:** The trailer of `TestFixerRun_Outcomes` names session naming, log and kept-report assertions, but whole outcome rows went.
The trailers of `TestFinalize_GateAndFixer`, `TestFinalizeVerify_FailureRecord` and `TestRunAheadAlign` also leave cases out.
The trailer of the pre-verify test names the hub flow as cover, and that of the paused wait names a test with no pause in it.

### [MEDIUM] The trailers give no measured cause
**Location:** `internal/landingshed/fixerrun_test.go#TestFixerRun_Outcomes`
**Issue:** The rubric asks for a measured cause behind each removed assertion.
The board entry asks for the removals by a rule about risks, so no reachable figure can name one, and the finding goes to the parent.

### [LOW] The ancestry fake ignores its arguments
**Location:** `internal/landingshed/fixerrun_test.go:134`
**Issue:** `fixerRun.run` asks whether the task head holds the moved remote tip.
The old fake answered by argument pair, and the rows of a move that is no push would have failed on a swapped query.
The new fake answers false to everything, so the kept row passes either way.

### [LOW] The MergeShuttle row lists files that do not use it
**Location:** `docs/research/no-fake-other-modules/loom-landing.md:101`
**Issue:** A search of `internal/landingshed` finds `shedfake.MergeShuttle` only at `finalize_integration_test.go:53-54`.

### [LOW] Two kept tests are not accounted for
**Location:** `_lym/landing/summary.md:45`
**Issue:** The record's acceptance criteria ask that each narrow test left in the part's files is on D3's list or named with its risk.
The batch, queue and join tests are covered by the file names the description gives, but `finalize_unlocked_test.go` is not among those files.

### [NIT] Rewritten doc comments on test functions
**Location:** `internal/landingshed/finalize_preverify_test.go:36`
**Issue:** The comment rules say a test function has no docstring, since its name is enough, and the style around it is no reason to depart from that.

## Rejected

- The unreadable lock record at acquire lost its row (part of lens code-scope finding 1): `TestFinalize_LockRecheckAndLanding` still drives Finalize to refuse an unreadable record before the landing.
- The `MergeShuttle` row as unrequested scope (lens code-scope finding 2): the same defect as F11, kept once as an untrue row.
- The trailer of the paused wait as a finding of its own (lens code-affected-set finding 4): folded into F8.
- The removed pre-verify rows of a failure fixed before the lock and of a parent moved during the gate (part of lens code-affected-set finding 1): `preVerifiedStands` compares both heads, so a wrong answer costs one more gate under the lock, and only the description is at fault, which F8 covers.
