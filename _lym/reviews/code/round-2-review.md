---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "childDriving now ends in battenWatchedInStep (internal/battencli/notices.go), which compares the marker against the files-judged orch destination and the dobby pid from dobbyReading, the same inputs markWatched in internal/battencli/wire.go writes from. A stale marker reads ChildDriving false, so the run gets its probe pass and refreshWatched resyncs it. Where the file walk picks a held orch above its start, ParentOrchHeld reports unsettled and the run keeps its passes. The new unsynced row pins it."
  - id: F2
    status: open
    answer: Held by the parent and no added entry settles it; the arbiter's ruling arbiter-r1-004f87 accepts the gap, which the parent applies.
  - id: F3
    status: resolved
    answer: The childDriving read in dobbyRunViews logs through the unreadableChildDriving episode set and returns nil, so a failed read leaves only that run's flag false and the listing goes on, matching how lockStep warns and continues on an unreadable lock record.
  - id: F4
    status: open
    answer: Held by the parent and no added entry settles it; the arbiter's ruling arbiter-r1-5af1cb accepts the narrowing, which the parent applies.
  - id: F5
    status: resolved
    answer: runningStep's reason now names the status write and each case that keeps probe passes, among them a parent lock naming the run and an out-of-date watched marker.
  - id: F6
    status: resolved
    answer: "RunView.ChildDriving's comment now opens \"ChildDriving reports whether\"."
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: decision
    location: _lym/landing/summary.md
    summary: The Goal asks for the result to be measured as lym process starts and CPU seconds per hour with ten runs in flight, but no commit and not the change description carries that figure.
    fix: "Leave the code as it is and defer this finding to the run's parent, who picks one of two choices: accept the gap, as the arbiter's ruling arbiter-r1-004f87 already does with the follow-up board note dobby-pass-wave-followup-004f87; or build what is missing, a before-and-after figure of lym process starts and CPU seconds per hour taken from a deployed build of this branch's tip under a dobby with about ten runs in flight, which no branch checkout can produce."
  - id: F2
    carries: F4
    severity: LOW
    class: decision
    location: internal/battencli/dobbyreads.go#childDriving
    summary: The skip covers only a running child under a held Go driver lock, so an llm-driven running child and a halted child whose revival is spent still cost a three-process pass on every probe tick, although their state does not change between ticks.
    fix: "Leave the code as it is and defer this finding to the run's parent, who picks one of two choices: (a) accept the narrowing, as the arbiter's ruling arbiter-r1-5af1cb already does with the follow-up board note dobby-pass-wave-followup-5af1cb; or (b) extend childDriving to the other unchanged states, building a process-free live-driver reading for an llm-driven child and a reading that a halted child's revival is spent with no binary re-step due, neither of which the listing has today."
---

### [MEDIUM] No per-hour figure of process starts and CPU

**Location:** `_lym/landing/summary.md`
**Issue:** Carried from round 1 F2, held by the parent.
The change description states that no before-and-after figure is given.
The arbiter's ruling arbiter-r1-004f87 accepts the gap, and no added entry settles it, so it stays open for the parent.

### [LOW] Skip covers only the Go-driven running child

**Location:** `internal/battencli/dobbyreads.go#childDriving`
**Issue:** Carried from round 1 F4, held by the parent.
childDriving still returns false early for any child whose status is not running or whose Go driver lock is not held.
The arbiter's ruling arbiter-r1-5af1cb accepts the narrowing, and no added entry settles it, so it stays open for the parent.

## Focus verdicts

- Marker resync under a skipped pass: not a defect.
  childDriving reports driving only when `battenWatchedInStep` finds the marker as `markBattenWatched` would leave it.
  `markBattenWatched` reaches `runParentRecorded`, which for a present pair calls `orchcli.ParentOrchRecorded`, a walk from the pair's parent through `orchroute.FromPair` with `OrchLive`.
  `ParentOrchHeld` runs the same `FromPair` walk with `orchroute.HoldsStrand` in place of `OrchLive`.
  `Destination` already answers the start worktree from `HoldsStrand` in both walks, so they agree there.
  Above the start, any worktree whose strand reed's state holds makes the answer unsettled, which reads as out of step.
  `Live` returns true only for a strand reed tracks, so when no upper worktree holds a strand, both walks pass every upper worktree by and end at the same place.
  A marker whose pid no longer matches the live dobby, after a dobby restart or for a hand pass, reads out of step too.
  So any change in whether the orch strand is recorded, or in the dobby's pid, turns ChildDriving false on the next listing.
  The next probe tick then plans a continue pass, and that pass's `refreshWatched` rewrites or removes the marker.
  A failed marker write leaves the marker stale, which keeps the passes coming.
  The resync rides on the listing's own check, and `drivePasses` keeps `d.busy` set for a driving run, so the probe tick that carries it still comes.
- Listing failure on an unreadable lock directory: not a defect.
  The closure at `internal/battencli/dobbyreads.go:422` swallows childDriving's error into the `unreadableChildDriving` episode and returns nil, so the listing goes on.
  An unreadable single record is skipped by `runLockRecord` for both the listing and batten's `lockStep`, and a failed `List` warns in `lockStep` and keeps the run's probe passes in the listing.
  Both sides read the same records with the same function, so they agree.
- runningStep's wait reason: not a defect.
  It names the status write and the three cases that keep a running child's probe passes: no driver held, a parent lock naming the run, and a watched marker out of date.
  The unsettled orch walk is part of "out of date" in `battenWatchedInStep`'s own terms.
  The read-failure fallback and the batten-side triggers (batten status write, start, lift, advance, owed full pass) go unnamed.
  Those are corners an operator reading the reason needs no action on, so the wording holds.

## Other checks

- `lym gate test ./internal/dobbyengine ./internal/orchroute ./internal/orchcli` passed at tier0: 1724 passed, 0 failed.
- batten's per-pass checks a skipped pass no longer runs on a running child were read.
  `noticeCondition` (`internal/battenshed/notice.go`) raises nothing for a running child.
  The owner check's outcome reaches the dobby through the listing's `OwnedElsewhere` verdict.
  The run's stall watch and notices run in the dobby's own loop.
- The re-judge after a code-tip settle in `dobbyRunViews` rereads the same FSM records, so `view.Run` does not change under the ChildDriving computed before it.
