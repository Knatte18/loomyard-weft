---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: handler
    location: internal/loomcli/parentpush_integration_test.go#TestParentPush
    summary: "The new subtest AFailedDoneWriteHoldsBackNoPushOfALaterLanding replaces deps.Parent.DoneWrite with a function that returns a hand-written error (`the board is busy`) for run one, a stand-in for the board module's output that PATTERN-test-stand-ins forbids."
    fix: "Choose one. (a) Provoke the done-write failure in the real board module through state it reads, as PATTERN-test-stand-ins allows (remove a file or make it unreadable, or write state through the module's own writer), and keep the subtest's assertions that origin reaches two's tip and that one's landing still stands. Unverified: no state that fails run one's SetStatusPushed alone was found. Store.validateWrite (internal/boardengine/store.go:482) refuses only on recipe, issue, dependency, cycle, isolation and label rules, none of which a plain status write trips. A whole-board failure such as permkit.Chmod on board.json also fails two's done write, so the assertion on two would change to `two not done, both landings standing`. It is also unverified that prepareParent's PullBolt refresh and pushParent's owner reads pass over an unreadable board.json. (b) Keep the stand-in and have the run's parent record the departure from PATTERN-test-stand-ins as an accepted exception, since no real-state route was found."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/parentpush_integration_test.go#TestParentPush
    summary: "Nothing pins that settleParent returns the unsettled failures as owed after the push (internal/runpusher/parent.go:668). AFailedDoneWriteHoldsBackNoPushOfALaterLanding asserts only errors.Is(err, errPassWaits), which a nil return also produces, because the standing landing keeps the target ahead and awaitInterval reaches the fake Wait. The backoff and the stuck-ledger Warn depend on that owed return."
    fix: "In AFailedDoneWriteHoldsBackNoPushOfALaterLanding, after runpusher.Run returns, also assert that the landing entry's IntervalS (f.entry(pushledger.LandingKey).IntervalS) equals the doubled interval, which recordAttempt writes only for an owed result (internal/runpusher/run.go:369-380). Expect min(2 × base, ceiling) in seconds, where base is deps.Timing.Interval or one minute when zero and ceiling is deps.Timing.Ceiling or five minutes when zero; a landed push would write the base instead. Unverified: that the test still fails once parent.go:668-670 returns nil."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/parentpush_integration_test.go#TestParentPush
    summary: "No test covers pushParent's new skip of a landing whose tip origin holds (internal/runpusher/parent.go:559-566). In the only subtest with an unsettled on-origin landing, the newer landing two is the allowed tip whether or not the skip is there, so removing the skip fails nothing. The non-fast-forward push the summary says the skip prevents is unpinned."
    fix: "Add a subtest to TestParentPush in which an unsettled landing whose tip origin holds would otherwise be the newest allowed tip, and origin's branch is ahead of that tip. For example: land one, push the prime, fail one's done write as F1's chosen route allows, then push another commit to origin's branch from f.clone(f.h.CodeBare, f.branch). Run a pass and assert that origin's tip is unchanged, that f.requireRefusal() finds no failed-push record, and that one's landing still stands."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/parentpush_integration_test.go#TestParentPush
    summary: "No test pins the negative side of the DoneWrite not-found check (internal/runpusher/parentseams.go:239), that a real SetStatusPushed error other than ErrTaskNotFound still surfaces. A seam that swallowed every error would pass every test, and the round's focus asks for this side."
    fix: "Add a subtest that builds the real seams with f.deps(target) and provokes a board write failure that is not a missing entry, through state the board reads. Then call deps.Parent.DoneWrite(\"one\") on a run whose entry exists, and assert a non-nil error that errors.Is does not match to boardengine.ErrTaskNotFound, and that f.done(\"one\") is false. Unverified: which provocation hubforge supports. Candidates are permkit.Chmod on the board's board.json (it is unverified that the bolt pull before the write passes over it) or an unreachable board origin, which should wrap boardengine.ErrOwnerOriginUnreachable."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/parentpush_integration_test.go#TestParentPush
    summary: "RecordLanding's origin conjunct is unpinned (internal/runpusher/parentseams.go:69): no row records a landing whose run's entry is done while origin lacks its tip, so a landingSettled that ignored OriginHolds would pass every test. Its fail-open path, where a failed board or origin read logs and records (internal/runpusher/parent.go:739-743), has no row either."
    fix: "Turn the settledAgain table in TestParentPush into one that also asserts a recorded landing. Add a row where the run's entry is marked done (f.board().SetStatusPushed(run, &done)) and origin lacks the tip (land without pushing the prime), and assert that RecordLanding leaves exactly one landing for the run. Optionally add a row that makes the board unreadable with permkit.Chmod before RecordLanding and asserts that the landing is recorded."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/runpusher/parent.go#SettleRefused
    summary: "SettleRefused now returns owed(unsettled) even after clearRecordedGap cleared the refusal. Its one caller, settleIfRefused (internal/beamcli/dobbydeps.go:363-374), logs that as `a refused parent target was not settled` when the refusal is in fact cleared. No test covers this new owed return."
    fix: "In SettleRefused, return owed(unsettled) only when held.standing() and the refusal was recorded. When the refusal is not standing, return clearRecordedGap's error alone, since the pusher the dobby starts on its next tick retries the landing and its owed streak logs a repeated cause. Update the doc line at internal/runpusher/parent.go:677 to say a landing left unsettled is returned as owed only while the refusal stands."
---

### [BLOCKING] A new test stands in for the board module's done-write failure

**Location:** `internal/loomcli/parentpush_integration_test.go`, subtest `AFailedDoneWriteHoldsBackNoPushOfALaterLanding`

**Issue:** The subtest replaces `deps.Parent.DoneWrite` with a function that returns `errors.New("the board is busy")` for run `one` and passes other runs to the real seam.
In production the seam is filled by `runpusher`'s `parentSeams`, which calls `boardengine`'s `SetStatusPushed`.
The hand-written error therefore simulates the board module's output.
PATTERN-test-stand-ins says an error of another module is provoked in the real module through the state it reads, and that no change adds a stand-in the rule forbids.
The wrapper is not the allowed pass-through kind, since for `one` it answers instead of calling the module.
No board state was found that fails one run's status write alone, so the choice of route is left to the parent.

### [MEDIUM] settleParent's owed return for an unsettled landing is not pinned

**Location:** `internal/loomcli/parentpush_integration_test.go`, `TestParentPush`

**Issue:** The test's only check on the pass result is `errors.Is(err, errPassWaits)`.
A `settleParent` that returned nil would also produce it: `deps.Push` succeeds, the standing landing keeps the target ahead, and `awaitInterval` calls the fake `Wait`.
The owed return drives the interval backoff and the repeated-cause Warn, the fourth Fix bullet's visibility, so a regression would silence a stuck ledger again.

### [MEDIUM] pushParent's skip of an on-origin landing has no test

**Location:** `internal/loomcli/parentpush_integration_test.go`, `TestParentPush`

**Issue:** The skip at `internal/runpusher/parent.go:559-566` keeps an unsettled landing whose tip origin holds out of the push candidates, so its tip is never pushed behind origin's and refused.
In the only scenario with such a landing, a newer landing is the allowed tip either way, so the skip's absence goes unseen.

### [MEDIUM] The DoneWrite not-found check's negative side is unpinned

**Location:** `internal/loomcli/parentpush_integration_test.go`, `TestParentPush`

**Issue:** The prune subtest proves a missing entry counts as done.
No test proves another `SetStatusPushed` failure still returns an error from the real seam, because the one failing-done-write subtest replaces the seam whole.

### [MEDIUM] RecordLanding's origin check and fail-open path are unpinned

**Location:** `internal/loomcli/parentpush_integration_test.go`, `TestParentPush`

**Issue:** Both new `settledAgain` rows have origin holding the tip, and every other `RecordLanding` call in the tests is for a run whose entry is not done.
Dropping the `OriginHolds` conjunct from `landingSettled` would fail no test.
Yet that conjunct is what keeps a done run's landing recorded while its tip is still off origin.

### [LOW] SettleRefused reports a cleared refusal as unsettled

**Location:** `internal/runpusher/parent.go`, `SettleRefused`

**Issue:** After `clearRecordedGap` clears the refusal, `SettleRefused` still returns `owed(unsettled)`.
`settleIfRefused` logs any error as the target not being settled.
Whether the pusher restarts is unaffected, since `settleIfRefused` returns the `stands` it read before settling.
So the effect is a misleading failure episode in the dobby's log, with no test of this return.

## Rejected

- Merge danger door: the change description calls `two-way`, and the diff pushes nothing new outward. It removes a stall in front of the same fast-forward pushes of recorded landing tips, writes no record format another binary reads, and changes no config meaning. Reverting it leaves state the old code reads.
- `owedStreak` compares causes by error text, so a cause whose text varies between attempts never logs. Every owed parent failure this task is about joins stable text (`mark run <run> done: …`), and the Fix bullet asks for failures `the same way`. Not a defect.
- `DoneWrite` counting any missing entry as done, including one an operator removed by hand: the first Fix bullet asks for exactly that.
- The one-line doc change in `internal/boardengine/board.go`: it documents the error `SetStatusPushed` now wraps, which the `DoneWrite` change relies on. It is forced by a licensed change, not extra scope.
- The `Root-Cause:` trailer on f497425f6 names the defect the diff removes: `settleOnOrigin`'s owed return for any failed done write, `task not found` included, and `settleParent` returning before `pushParent`. Both are changed.
- The `q.addRun("other", "", false)` added to `TestFinalizeQueue_LandsABatch`: it restores the fixture's premise under the new `RecordLanding` rule. It loosens no assertion.
