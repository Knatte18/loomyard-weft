---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

F8 is a `decision`-class finding held by the parent; it is left out of this report.

Commit `264acdf91` (F1, F2, F5, F6, F7 share `piecer.go` and `piecer_test.go`) and the self-check follow-up `4cd9d9e80`:

- F1: `settlePiecer` calls `sendOwedLine` for a piecer with an `OwedLine` only while `d.probeDue` holds.
  `sendOwedLine` counts a failed send as an attempt only on a probe tick, so `piecerPostAttempts` spans probe ticks.
  The hand-on's first send stays on the hand-on tick and counts only on a probe tick.
  The doc comments of `sendOwedLine`, `settlePiecer`, `piecerPostAttempts` and `PiecerState.Attempts` say probe ticks.
- F2: `TestPiecer_ChaseOfAnUnsettledHalt` is a table over the severe harness wired with `wirePiecer(t, h, AutonomyFull)`.
  Rows: the present unsettled-halt sequence, a halt with settle orch, and an agent's open question.
  The red-check added `stallKindHalt` and `stallKindQuestion` to `piecerStallKinds`: both new rows failed (a piecer started, no orch line); the first row passed.
- F5: `recordPiecerSettle` records `DeliveryBatched` when the settle line failed to send, and `DeliveryWake` when it was sent.
- F6: `dropPiecer` returns its error.
  The settled case drops the piecer first and returns on a failed write, so no event is written until the drop succeeded.
  The other callers discard the error: each already relies on the next tick retrying.
- F7: an unreadable verdict is handed on only once the deadline from `agentDeadline` has passed.
  The row `AVerbTheTableDidNotOpenHandsTheStopOn` advances the clock past the deadline before its settling tick.

Tests added by the self-check, each red-checked:

- `TestPiecer_AVerdictThatDoesNotParseWaitsForTheDeadline`: with the deadline case removed, the piecer was handed on at once and the test failed ("piecers in flight = 0; want 1").
- Row `AStopHandedOnWhileTheOrchIsUnreachableSurvivesFastTicksAndIsSentOnAProbeTick`: with the `probeDue` guard in `settlePiecer` forced true, the orch got no line and the row failed ("orch lines = []").
- Both breaks were restored; `git diff` showed only the intended text before commit.

Other commits:

- `54aa13067` F3: `role-autonomy.md` names the batten-row exclusion in the Chases paragraph.
- `e16d135e1` F4: `unnamedBeamKeys` holds `beamsetting.PiecerKey` and `beamsetting.PiecerTimeoutMinKey`, and the doc comment names both.
- `5160b3643` F9: the escalation line no longer says "without running a verb".

The gate for `./internal/dobbyengine` and `./internal/landingshed` passed (tier0, no failures).
`lym loom lint-comments` reports ok.
No test was loosened.

## Self-check

- fix-consistency, LOW, `piecerPostAttempts` and `PiecerState.Attempts` comments still said ticks: fixed as proposed.
- fix-consistency, LOW, `beamsetting.go:6-7` and `docs/overview.md:2228` omit the piecer keys: disputed (premise false).
  The package comment lists the keys of the dobby's batched report, which the piecer keys are not (`internal/beamsetting/beamsetting.go:6`).
  The overview row names the autonomy and report keys, and the piecer keys fall under its "any other per-worktree config key" row (`docs/overview.md:2229`).
- fix-code-correctness, LOW, F7 branch untested: fixed with `TestPiecer_AVerdictThatDoesNotParseWaitsForTheDeadline`.
- fix-code-correctness, LOW, F1 probe-tick counting untested: fixed with the new `TestPiecer_ChaseOfAnUnsettledHalt` row.
- fix-code-correctness, LOW, F5 delivery untested: no test added.
  F5 is not a coverage gap, and a wrong delivery loses no data: the event is still recorded.
- fix-proposal, LOW, an unreadable verdict that is final waits until the deadline: disputed (every fix worse).
  A half-written file can parse into a refused value, so no read error is known final before the deadline, and handing on early is the F7 defect.
- fix-proposal, LOW, `agentDeadline` read on every tick: fixed differently; the deadline case moved after the verdict cases, so it is read only when needed.
- fix-proposal, LOW, drop-then-record is at-most-once: disputed (every fix worse).
  The other order repeats the event on every tick of a failing write, which is F6's defect (`internal/dobbyengine/piecer.go:406` in the review).
- fix-affected-set: no findings.

## Disputed

- fix-consistency finding on `beamsetting.go:6-7` and `docs/overview.md:2228` (self-check, not a review finding): premise false, evidence above.
- fix-proposal findings on F7's wait for a final refused verdict and on F6's at-most-once order (self-check): every fix worse, evidence above.

## Deferred

None.

## Rulings

None.
