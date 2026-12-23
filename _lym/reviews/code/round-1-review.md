---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize.go:1226
    summary: "A fixer change that still fails the gate is recorded as let through when the parent has moved, so its lines leave the fix caps and two under-cap halves can land over the cap with no fix review."
    fix: "In internal/landingshed: stop calling judgeFixerChange for fixerEndParentMoved in runFixer (finalize.go). Instead add an optional list of commit ranges to FixerAttempts in fixerattempts.go (for example Carried, json carried,omitempty, each entry a from and a to commit). On fixerEndParentMoved, clear the pending FixReview as today, append the range rec.Baseline..task head to it when the two differ, write the record, and then call endPassForParent. In rebaseAfterParentMerge, also move Baseline past the parent merge when merge.TaskHead equals the last carried range's to commit; today it moves only on rec.Judged. In judgeFixerChange, judge one fabriclayout.LineChange that sums Lines and joins Paths and AddedLines of LineChange(Baseline, head) and of every carried range, and let the Baseline == head shortcut pass only when nothing is carried. runFixReview takes one range, so name the carried ranges in the capReason text it is given (how the fix review stencil words that value is unverified). Empty the list when judgeFixerChange lets the change through. Extend the subtest \"a failing gate over a parent that has moved merges it and gates again before a fixer turn\" of TestFinalize_GateAndFixer with a row whose two turns are each under FinalizeFixMaxLines and together over it, and assert that one fix review runs."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize.go:1234
    summary: "When a fixer's turn leaves the gate failing over a moved parent and the change is over the caps, a fix review, and after a rejection a new fixer session, runs before the parent is merged, against the added decision that a fixer starts only on a tree holding the current parent."
    fix: "In runFixer (internal/landingshed/finalize.go), do not call judgeFixerChange on fixerEndParentMoved: keep the failure and FixReview clearing, then return endPassForParent, so the parent is merged and gated before any fix review or fixer session. The change must still be measured later: Baseline..head would count the parent's commits after the merge, so carry the fixer's range as F1's fix describes and judge it once a gate passes. Rewrite the runFixer docstring lines \"So does an end over a parent that has moved, and the run then starts over from the lock-free merge.\" and \"The change is judged before that merge, since the caps would count the parent's commits after it.\" to match. Extend the moved-parent subtest of TestFinalize_GateAndFixer with a row whose first turn is over the caps and leaves the gate failing while the parent moves, and assert that no fix review session starts before the next gate."
  - id: F3
    severity: LOW
    class: design
    origin: handler
    location: internal/landingshed/finalize_stand.go:99
    summary: "A pull-request landing that waits behind a queued run has no queue entry, so that run's batch wait counts it as arriving now and waits for it, and the two sit idle for each other until landing.batch_wait_min ends."
    fix: "In standBehindQueue (internal/landingshed/finalize_stand.go), when the queue holds no entry of the run, write one that already carries the failed outcome before the lock is freed: one Queue.Join of an Entry with Slug, Pair, RunID, PID and StartTime from Deps.Lock.Owner, TaskHead, JoinedAt, Outcome landingqueue.OutcomeFailed and Commit set to the task head. Join keeps the outcome of a new entry as given, runsDue skips a run that has an entry, and queuedRuns skips an entry with an outcome. joinQueue returns early for a landing that needs GitHub and leaves the entry alone, and Done removes it. Unverified: what removes the entry of a run cancelled while it waits, since Prune keeps an entry with an outcome; check the cancel path first. Update the sentence \"A landing that needs GitHub writes no entry.\" in the Finalize.Call docstring and the matching claims in internal/landingshed/doc.go. Extend the stands table of TestFinalize_WaitsBehindQueuedRunsBeforeItLandsAlone with a pull-request landing that has no entry before the call."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize_stand.go:136
    summary: "A pause that covers the run ends its wait with stood still set, so after the resume the run takes the lock from a front ticket and lands alone ahead of the queued runs it stood behind."
    fix: "In waitBehindQueue (internal/landingshed/finalize_stand.go), set fz.stand.stood to false when the wait ends because PullRequest.PauseCovered answered true with no error, so the next pass under the lock stands behind the runs still queued. Keep stood set when that read fails, since a read that keeps failing would otherwise free and retake the lock without end; standPaused has to tell the two apart. The lock store grants no lock to a covered run, so the reset does not spin while the pause stands. Say this in the docstrings of waitBehindQueue and standState.stood. Add a row to the waits table of TestFinalize_WaitsBehindQueuedRunsBeforeItLandsAlone where PauseCovered answers true once, and assert that the run waits again before it lands."
  - id: F5
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/landingshed/finalize_queue.go:338
    summary: "A failed landing-queue read now ends the call in an error, while Goal 1 offers two choices for that path: into a batch, or waiting behind the queued runs."
    fix: "Leave the code in place and defer to the run's parent, who picks one: accept the error, since neither a batch nor a wait can be formed from a queue that cannot be read and runQueueUpkeep already ends the call on a queue error just before; or have the run wait and read the queue again with a growing pause before the call ends."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:33
    summary: "The change description says the gate after a fixer's own turn halts when it fails with no failed run, but only a farm fault halts there; a farm that refuses the call is judged a failure and re-prompts the fixer."
    fix: "Replace the line \"The gate after a fixer's own turn still halts when it fails with no failed run.\" in _lym/landing/summary.md with \"The gate after a fixer's own turn still halts on a farm fault, and a farm that refuses the call there still costs a fixer turn.\""
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:49
    summary: "The door is called two-way although the diff adds the key first_tip to landing.json, a tracked record another binary reads, which the final-summary spec lists as one-way."
    fix: "Set the line in the Merge danger section of _lym/landing/summary.md to **Door:** one-way."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:39
    summary: "The change description does not name TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, a changed cmd/lym test the latest verify did not run, among what was not run."
    fix: "In the Check by hand section of _lym/landing/summary.md, replace \"The tests of this change have been compiled and vetted, not run.\" with a line saying that the verify call did not run TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, and give its call: lym gate test --tier 0 ./cmd/lym -- -run '^(TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor)$'. In this review that call passed, and so did tier 0 of internal/landingshed, internal/landingqueue and internal/shedrun, so do not keep the claim that no test was run."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingwait/record.go:24
    summary: "The wait behind queued runs is recorded as lock_queue, but the definitions of that kind still describe only a stretch of the parent lock wait in which the lock is free."
    fix: "Widen the text of KindLockQueue in internal/landingwait/record.go to cover a wait, with no lock held, for queued runs to land first, during which another run may hold the lock. Do the same in the package doc in internal/landingwait/doc.go (\"A wait is either the batch wait before the parent lock or a stretch of the parent lock wait.\"), in the WaitLockQueue comment in internal/reportengine/timingwaits.go, and in internal/landingshed/doc.go at \"Finalize adds the batch wait, and each stretch of its parent lock wait\"."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingqueue/queue.go:41
    summary: "OutcomeFailed is now also given to a run that waits behind queued runs, which nothing failed, while its comment and two neighbours name only a failed gate, a fixer or a fix review."
    fix: "Add the run that waits for queued runs to land first to the OutcomeFailed comment and to the Entry.Commit comment (\"A run its own fixer or fix review took is held at its task head.\") in internal/landingqueue/queue.go, and to the keepOutOfBatches docstring in internal/landingshed/finalize_queue.go, whose reason is only \"while a session works on its branch\"."
  - id: F11
    severity: NIT
    class: consistency
    origin: handler
    location: internal/landingshed/finalize_stand_test.go:18
    summary: "The new test function has a docstring, which scribe:code-quality rules out, and the docstring of takesMovedParent names another symbol."
    fix: "Delete the two-line docstring of TestFinalize_WaitsBehindQueuedRunsBeforeItLandsAlone in internal/landingshed/finalize_stand_test.go; the file header already says what it covers. In internal/landingshed/finalize_moved.go, reword the takesMovedParent docstring without the name movedMergesBeforeFixer, for example \"It is while the parent has moved and few enough such merges have been made in a row, and each true answer counts as one.\""
---

No finding blocks the landing.
The three goal points and the added decision are built, apart from the paths in F1, F2 and F5.
I ran tier 0 of `internal/landingshed`, `internal/landingqueue` and `internal/shedrun`: 1347 passed, 4 skipped, none failed.
The `cmd/lym` test the directive lists as unrun passed too.
The findings below come from reading the code; no test shows F1 to F4 failing.

### [MEDIUM] A failing fixer change leaves the fix caps when the parent has moved

**Location:** `internal/landingshed/finalize.go:1226`
**Issue:** On `fixerEndParentMoved`, `runFixer` calls `judgeFixerChange`, whose `letThrough` sets `Judged` to the head although the gate has just failed there.
The next pass merges the moved parent, and `rebaseAfterParentMerge` finds `merge.TaskHead == rec.Judged` and moves `Baseline` to the merge commit.
The next turn is then measured alone.
Two turns that each hold 80% of `FinalizeFixMaxLines` land together with no fix review, while with an unmoved parent they are measured from one baseline and reviewed.

### [MEDIUM] A fix review and a new fixer can run before the moved parent is merged

**Location:** `internal/landingshed/finalize.go:1234`
**Issue:** The same call runs the fix review when the change is over the caps, on a change whose gate has just failed.
A rejection calls `runFixer` straight from the review loop, which starts a session with no moved-parent check, and the last review round halts the row.
The added decision says: "The fixer starts only when the gate still fails on a tree that holds the current parent."
The code-scope lens reported the same path.

### [LOW] A waiting pull-request landing and a first-pass run wait for each other

**Location:** `internal/landingshed/finalize_stand.go:99`
**Issue:** `joinQueue` writes no entry for a landing that needs GitHub, and `keepOutOfBatches` does nothing without one.
A queued run in its batch wait therefore finds the waiting run in `runsDue`: it is running, at Finalize and without an entry, and `timeToFinalize` answers 0.
The template says the same: "a run already at Finalize with no queue entry counts as arriving now".
The queued run waits for the pull-request run, which waits for the queued run.
The batch wait bounds this, so it costs up to `landing.batch_wait_min` and deadlocks nothing.

### [LOW] A pause ends the wait for good

**Location:** `internal/landingshed/finalize_stand.go:136`
**Issue:** `standBehindQueue` sets `stood`, and `waitBehindQueue` clears `behind` before it polls.
A covering pause ends the wait, and the pass goes on to the lock with `front` set.
The lock store keeps a front ticket for the covered run, so after the resume it can take the lock first.
With `stood` still set, it then lands alone ahead of the runs it stood behind.
A pause asked for with `--after` is not affected: it halts the row, and a new process stands again.

### [LOW] A failed queue read is neither batched nor waited out

**Location:** `internal/landingshed/finalize_queue.go:338`
**Issue:** Goal 1 names the failed read in `othersQueued` and asks: "Take such landings into a batch, or have them wait behind the queued runs; the plan picks which, per path."
The diff returns an error instead.
That removes the solo landing, and the change description states it, but it is a third choice the record does not offer.

### [LOW] The description overstates the halt after a fixer's turn

**Location:** `_lym/landing/summary.md:33`
**Issue:** After a fixer's turn, `verifyGate.verdict` halts on `Unjudged`, which includes a farm fault, and on `BudgetOnly`.
A call the farm refused leaves only an error envelope, which `failedWithNoFailingRun` recognises, but the fixer's gate never calls that function.
Such a call is judged a failure and charges the fixer another turn.
This behaviour is older than the diff; only the claim is wrong.

### [LOW] The door is called two-way

**Location:** `_lym/landing/summary.md:49`
**Issue:** The final-summary spec says: "The door is one-way for a record or board format another binary reads".
The diff adds `first_tip` to the landing record in the tracked kept directory.
The key is optional and an older binary keeps it on a rewrite, so the practical risk is small, but the spec makes no exception for that.

### [LOW] An unrun changed test is not named

**Location:** `_lym/landing/summary.md:39`
**Issue:** The directive lists `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor` as changed and not run by the latest passing verify.
The description says only that the tests of the change were compiled and not run, and names neither the test nor its call.

### [LOW] The `lock_queue` wait kind no longer matches its definition

**Location:** `internal/landingwait/record.go:24`
**Issue:** `waitBehindQueue` records its whole wait as `KindLockQueue`, defined as "a stretch of the parent lock wait in which the lock is free but another run's turn comes first".
During this wait the run is not in the lock's queue, and the queued runs hold the lock while they land.
A reader of the timing report would take the time for waiting at a free lock.

### [LOW] The `failed` outcome has a third cause its comments leave out

**Location:** `internal/landingqueue/queue.go:41`
**Issue:** `standBehindQueue` gives a run the `failed` outcome through `keepOutOfBatches` to keep it out of batches while it waits.
The `OutcomeFailed` and `Entry.Commit` comments and the `keepOutOfBatches` docstring still explain the outcome by a failed gate, a fixer or a fix review alone.

### [NIT] Two docstrings break the comment rules

**Location:** `internal/landingshed/finalize_stand_test.go:18`
**Issue:** `scribe:code-quality` gives a test function no docstring, and lets a docstring name no other symbol.
The new test function has one, and the docstring of `takesMovedParent` names `movedMergesBeforeFixer`.

## Rejected

- code-correctness 3, a batch culprit sent back for a moved parent keeps its `failed` outcome and lands alone: a run with outcome `failed` and no fixer change already landed alone before this diff, the goal does not list that path, and `doc.go` and the change description both state it as a bound.
- code-affected-set 3, commit `a715c64f3` has no `Root-Cause:` trailer: it renames a variable this branch introduced and fixes no defect of the base, and the four commits that fix the asked defects each carry the trailer.
- Handler, no test makes the lock stop naming the run after an outage pause: both landing paths check the lock again right before they land, so a break in the outage check lands no wrong code, and the test-economy rule admits no test for it.
- Handler, a refusal that no passage of time mends, such as an unknown gate key, repeats with the lock held: the goal asks for calls "until a call judges code or the context ends", a runner crash, a gate config that does not load and a lost binary stay out of the loop, and the orchestrator is told the way forward.
