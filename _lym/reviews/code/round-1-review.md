---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbydeps.go#tearDownLeftover
    summary: After a halted review's pair is torn down, its batten run record stays standing, which a landed review's teardown never leaves behind, and the teardown result's Warning naming the follow-up is discarded
    fix: "In tearDownLeftover, keep the pairteardown.Result that teardown.Run returns instead of discarding it with `_`. When its Warning is not empty, log it at Warn, so the stale record is visible. Then settle the halted review's batten record after a successful removal, so the run leaves the dobby's run list as a landed review's does. Unverified: whether an in-process route exists for a beamcli caller to clear a halted, not cancelled, batten record the way removeCancelledRunRecord (internal/pairteardown/followup.go) clears a cancelled one. If none exists, logging the Warning is the reachable part, and the clearing goes to the run's parent as a gap to accept or build."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-pair-remote.md:122
    summary: The pattern background lists every kind of leftover pair the dobby tears down and leaves out the new halted-review kind
    fix: "In pattern/PATTERN-pair-remote.md, extend the bullet that opens `The dobby tears down the leftover pairs of its runs through internal/pairteardown alone:` with the halted review run's pair. It is removed locally once neither the branch it reviews nor its pull request stands."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbydeps.go#tearDownLeftover
    summary: A resume of a halted review that starts after the dobby read the view, and before the teardown, has its live driver ended, because the request sets no QuietWait and no RefuseWhenBusy
    fix: "In tearDownLeftover's pairteardown.Request, set `RefuseWhenBusy: pair.Kind == dobbyengine.LeftoverHaltedReview`. A resumed run's busy driver then refuses the teardown, which the leftover loop logs as failing and retries at its backoff, instead of ending the driver."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/pairteardown/teardown.go:58
    summary: Request.Landed is documented as the caller knowing the pair's work landed, and removalOf's doc speaks of a landed review pair, yet the diff now sets Landed for a halted review that landed nothing
    fix: "Reword the Request.Landed doc comment (internal/pairteardown/teardown.go:58), the removalOf doc (internal/pairteardown/removal.go:54-57) and the Board claim paragraph of internal/pairteardown/doc.go. Each should state that Landed marks the board entry done after the removal: for a pair whose work landed, or for a review pair whose subject is gone."
  - id: F5
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/passes.go#RunView
    summary: The Goal asks for a subject-gone fact on the run view that gates leftoverKind, but the diff carries only that the run is a review and reads TaskStands inside the teardown; no ruling records the departure
    fix: "Two choices for the run's parent. (a) Accept the departure: behaviour matches the Goal, the pair goes only once reviewtask.TaskStands reads false, at the leftover backoff, and the change description's Design decisions section gives the reason. (b) Build the Goal's form: read TaskStands when the run view is built, paced by the leftover backoff, and gate leftoverKind on that fact instead of on Review."
---

The diff adds a leftover kind for a halted review, keeps its pair while `reviewtask.TaskStands` reads true, and otherwise removes it locally with the board entry marked done.
The gating in `leftoverKind`, the keep reasons and the failure handling are correct.
A failed `TaskStands` read returns an error, and the pair is kept and retried at the backoff.
The findings concern what the teardown leaves behind, docs the change made stale, and one race.

### [MEDIUM] A halted review's batten record outlives its torn-down pair

**Location:** `internal/beamcli/dobbydeps.go#tearDownLeftover`

**Issue:** `Teardown.Run` leaves the batten run record standing and reports the follow-up through `Result.Warning` (`internal/pairteardown/teardown.go:644-648`).
For a run stopped short of Land, `BattenFollowUp` asks for `lym batten cancel <slug> --remove` (`internal/pairteardown/followup.go:36-43`).
`tearDownLeftover` discards the result with `_`.
For a landed run that cost nothing, since its follow-up is empty.
For a halted review, the record of a blocked or still-running batten run stays.
`runfsm`'s order reads the batten record ahead of `BoardDone` (`internal/runfsm/state.go:76-80`), so the run never derives as landed.
`clearDoneRuns` clears only runs in batten state done (`internal/dobbyengine/donerun.go:43`).
The run therefore stays on the dobby's run list with no pair and its entry done.
When batten's state is running, it stays drivable.
The Goal asks for the pair to be torn down as a landed review's is, and a landed review leaves no such record.

### [MEDIUM] PATTERN-pair-remote's list of leftover kinds omits the halted review

**Location:** `pattern/PATTERN-pair-remote.md:122`

**Issue:** The background enumerates the leftover pairs the dobby tears down: landed, cancelled without keep, ended, and handed over.
The diff adds `LeftoverHaltedReview` (`internal/dobbyengine/leftover.go:38-41`), and leaves this rule document stale.

### [LOW] A resume racing the teardown has its driver ended

**Location:** `internal/beamcli/dobbydeps.go#tearDownLeftover`

**Issue:** `DriverLockHeld` and the in-flight check come from the tick's view, before `TaskStands` and `Teardown.Run` run.
With `QuietWait` zero and `RefuseWhenBusy` false, `waitQuiet` warns and ends a driver that is not quiet (`internal/pairteardown/teardown.go:654-670`).
A landed pair had no resume path, but resuming is the operator's documented way out of a halted review.
The impact is bounded, since the subject was just read as gone.

### [LOW] Request.Landed's contract no longer matches its callers

**Location:** `internal/pairteardown/teardown.go:58`

**Issue:** The field's doc reads "Landed says the caller knows the pair's work landed".
`tearDownLeftover` now sets it for `LeftoverHaltedReview` (`internal/beamcli/dobbydeps.go:801`), whose work never landed.
The `removalOf` doc and the Board claim section of `internal/pairteardown/doc.go` describe only landed runs too.

### [LOW] The run view carries "is a review", not the Goal's subject-gone fact

**Location:** `internal/dobbyengine/passes.go#RunView`

**Issue:** The Goal reads "give the dobby's run view a fact that a review's subject is gone, read through reviewtask.TaskStands at the leftover teardown's backoff, and let leftoverKind ... return a kind for a halted review with that fact".
The diff gates `leftoverKind` on `run.Run == runfsm.Halted && run.Review` (`internal/dobbyengine/leftover.go:111`) and reads `TaskStands` in `haltedReviewPairStays`.
The observable behaviour matches: the pair goes only once the subject reads gone, at the backoff.
The one added effect is a `teardown <slug> kept:` line once per episode.
Only a ruling can settle the departure, so it goes to the parent.

## Focus answers

- `leftoverKind` returns the halted-review kind only for `runfsm.Halted` with `Review`, and not for a halted run that reviews nothing, a running review, a pass in flight or a pause.
  `TestLeftoverKind` has a row for each of these.
  As the change description says, a halted review whose entry ended with batten not running takes the existing ended kind first.
- `TaskStands` is read at the teardown's backoff.
  A failed read returns an error and keeps the pair, and a standing subject keeps it with a `PairKeptError`.
- The reworked integration test keeps every earlier assertion and its reasons, and adds the halted-review keep and removal.
  It drives `tearDownLeftovers` from the kind, not from a run view.
  No test pins `dobbyRunViews` setting `Review` from `origin_branch`.
  A wrong value there only leaves a pair standing, which is no critical break, so this is no finding.
- The `cmd/lym/filelength_test.go` change lowers `dobbydeps.go`'s ratchet entry from 1267 to 1266, matching its current length.
  It is a tightening, not a loosening.
  `internal/dobbyengine/doc.go` sits at exactly the 1000-line cap after its compressions, which keep their meaning.
- The other `RunView` builders decide no leftover, so none needs `Review`.

## Rejected

- No other rejections: every fork finding was kept after it was checked against the code.
