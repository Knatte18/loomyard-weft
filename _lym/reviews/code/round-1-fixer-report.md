---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The level and seam checks now guard only a new nudge, as proposed. A recorded nudge is not handed on at once at any level, since that would end the wait on the first due tick at full, and after a level drop would claim no reply within 10 minutes before they had passed. It is waited out and reported whatever the level."
  - id: F6
    disposition: fixed
---

## Changes

- F1: added the nudge row to the autonomy table in `docs/overview.md`. `./internal/orchengine` passes.
- F2: `carryNudge` keeps the nudge while the child runs at its row visit, and records a settle only when the child runs at another one.
  A child that stops running drops it with no settle.
  `EndedAt` and its outcome texts are gone, and the doc comments, package doc, overview and change description say so.
  The fake child's `HistoryLen`, which the review left unverified, is `noticeFake.child.HistoryLen`.
- F4: the nudge's wait leaves out the run's paused intervals.
- F5: see the disposition above.
- F6: the orch role lists the `[dobby nudge]` line.
- From the self-check: a new nudge records the child's current row visit, not the place the stall opened at.
  Texts on the wait's clock and on a later stall at a visit are reworded.
- Gate repair: the verify command failed `TestGofmt_ModuleFilesAreFormatted` on the `nudgeFirst` call in
  `internal/dobbyengine/knockoff.go`, which lacked a space. It is formatted, and `./internal/testkit` and
  `./internal/dobbyengine` pass.

Red checks, all rows of `TestPiecer_TheDobbyNudgesTheAgentBeforeAPiecerTakesAnIdleStall`:

- With the settle moved to the same-visit branch of `carryNudge`, every row then present failed on its settle events,
  `FreshActivityAtTheSameRowVisitSettlesNothingAndIsNotNudgedAgain` and `ARunThatLeavesTheRowVisitIsSettled` among them.
- With the nudge recording `stall.Place`, `HistoryThatGrewBeforeTheNudgeIsNoMoveAfterIt` failed:
  repeated nudges, two false settles and no chase piecer.

F4 and F5 have no test of their own.

## Self-check

- fix-code-correctness, MEDIUM, a nudge can record an earlier row visit: fixed as proposed.
- fix-proposal, MEDIUM, the same defect: fixed with the row above.
- fix-consistency, LOW, a later stall at a visit does not always go on at once: fixed as proposed.
- fix-affected-set, LOW, the wait's clock is described as awake time only: fixed.

## Disputed

## Deferred

## Rulings
