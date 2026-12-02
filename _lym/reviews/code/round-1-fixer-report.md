---
dispositions:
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
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

F1 is a `decision`-class finding held by the parent; it is left out of this report.

## Changes

One commit (`3484a9b59`) holds F2–F10 and F12, since their files chain together; F11 is its own commit (`d6733d554`), and one self-check fix follows (`c874bf8e4`).

- F2: deleted `bugLabel` in `internal/beamcli/dobbyintake.go`; both uses take `gateslot.BugLabel`.
- F3: `intakeStep` returns the `TriageTick` and writes no `LastTick`.
  `tick` in `internal/dobbyengine/loop.go` records it through a deferred `recordTriageTick`, with `End` set when the tick returns.
  The test harness records through the same method.
- F4: `readIntakeOutcomes` trims the outcome word with the cutset the slug loop uses (`intakeWordCutset`).
- F5: `chainBelow` runs only at a triage tick; `advanceTriage`'s comment, `doc.go` and `_lym/landing/summary.md` agree.
  The summary's validator passes.
- F6: subtest `OutageAtFull`.
- F7: `failPosts` on the harness; `TestIntakeStep_UnderFull` drives a failed post, then the retry.
- F8: `TestReadIntakeOutcomes` deleted; its cases moved into `TestIntakeStep_UnderFull`'s done report, including a backticked failed line (F4) and a label that is an older entry's slug (F10).
  The failed issue is also kept in the 25h listing.
- F9: `NoteView.LevelUnread`, set in `bugNotes`; `recordedBugNotes` keeps the slug of an unread note the previous tick held.
  Added subtest `UnreadLevelHoldsNothing` for this coverage.
- F10: only the outcome word can read as folded; later words count only as filed.
- F11: header line removed from `internal/boardcli/intakestart.go`.
- F12: step text is `run the intake and triage step`; the `intakeReads` comment covers the state writes.

Gate repair: the first gate run refused on four comment lines (three wrapped or over 120 characters, one wrapped break) in
`internal/beamcli/dobbyintake.go`, `internal/dobbyengine/intake.go`, `internal/dobbyengine/intake_test.go` and `internal/dobbyengine/loop.go`.
They are now one sentence per line and under 120 characters; a further commit holds this repair.
A second gate run still named the wrapped `intakeReads` comment in `loop.go`; a last commit rewrites it as two sentences.
Gate: `lym gate test ./internal/dobbyengine ./internal/beamcli` then passed (tier0).

Red-checks, each through `lym gate test ./internal/dobbyengine -- -run <test>`, each restored with `git diff` empty afterwards:
- `OutageAtFull`: set `gap := false` in `advanceTriage`; failed (held = [], a triage line posted).
  `OutageBelowFull` still passed, as the review predicted.
- `UnreadLevelHoldsNothing`: made `recordedBugNotes` skip the keep; failed (held = [flaky-read]).
- `TestIntakeStep_UnderFull`, F4: removed the trim on the outcome word; failed (failed issue not read, second agent started).
- `TestIntakeStep_UnderFull`, F10: made later words read as folded; failed (`old-label` listed as folded into).
- `TestIntakeStep_UnderFull`, F7: dropped the `return false` after a failed intake post; failed (the record was cleared).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, stale `TriageTick.BugNotes` comment: fixed (`c874bf8e4`).
- fix-proposal, LOW, a note unread at its first appearance is never recorded and is held for good: disputed, `every fix worse` (below).
- fix-affected-set: no findings; it left F9's `beamcli` path unchecked, which needs a hub.

## Disputed

- Fork finding (fix-proposal, LOW), `every fix worse`: a note whose level fails to read at its first appearance is not in `LastTick.BugNotes`, so `chainBelow` holds it once its chain reads.
  Recording it would vouch for a note whose level full autonomy never read, and the triage would list it unvouched.
  Holding it is the conservative outcome, and the failure is logged once per episode.
  Evidence: `internal/dobbyengine/triage.go:68`, `internal/dobbyengine/triage.go:159`.

## Deferred

None.

## Rulings

None.
