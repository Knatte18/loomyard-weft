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
  - id: F8
    disposition: fixed
---

# Fixer-report, round 1

## Changes

Every finding was fixed as proposed.
Commits: `ec8ce0fcf` (F1, F3, F6, F7, F8, which share `stepnote.go` and `relayer.go`), `3c642c079` (F5), `10f32ea04` (F2), `561ab3a8b` (F4).

- **F1**: `RunStatus.HistoryLen` is now `RowExits`, the count of history entries whose outcome is done, reroute or skipped.
  `pairRunState` fills it, `askedStep` keeps it under `row_exits`, and `runMovedOn` compares row and `RowExits`.
  A halt or failure at the same row no longer closes the note.
  Comments in `stepnote.go`, `doc.go`, `relayer.go` and `dobbyrelay.go` say row exits.
  `answerer_test.go` uses `RowExits` and gains a tick with `State` blocked and the row and `RowExits` unchanged, asserting the note's status stays unset.
- **F2**: `orch-role.md` now says lym files the note when the run relay's answerer hands on the question, and that a question reaching the orch with no note takes one from the orch.
- **F3**: `takeUpStep` returns the error of a failed record read or first `putStep`; `settleAnswerer` returns it before `startHandOn`.
  Its doc comment says an unrecorded step leaves the verdict for the next tick.
- **F4**: the `PATTERN-run-relay.md` background names the note for an asked step and its close.
- **F5**: `OperatorStepNote` takes `key`, and its doc names a halt's or a question's key.
- **F6**: `closeUserNote` returns `(closed bool, err error)`; `settleSteps` records "closed the user note" only when closed, else "dropped the step of ...: its user note no longer stands".
- **F7**: the `Deps.Verb` doc says the relay reads, files and closes the notes.
- **F8**: `takeUpStep` strips every backtick from the step with `strings.ReplaceAll`.

Gate: `lym gate test --guards` over `internal/relayengine`, `internal/beamcli` and `internal/dobbyengine` passed before the commits, and `lym loom lint-comments` was clean.

Red-check: `TestRelay_AnswersAQuestionAtEveryLevel` (new blocked-state assertion).
With `runMovedOn` broken to also return true for a blocked state, it failed at `answerer_test.go:269` with "the note's status while the run halts at the row it asked at = done; want none set".
The break was restored and `git diff` came back empty.
The test sets `RunStatus` directly, so it cannot be run against the old `HistoryLen` rule; the break above is the stand-in.

## Self-check

- fix-code-correctness, LOW: `pairRunState`'s `RowExits` counting has no test. Disputed, premise false: see below.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

- fix-code-correctness LOW (counting in `pairRunState` untested), ground `premise false`.
  The finding asks for a test of a single case that needs a status file on disk.
  The test-economy rule makes such a missing test no finding unless the case broke before or guards something critical, and a note closed too early or left open loses no data and corrupts no record or run state.
  Evidence: the rule text in the round's instructions, `internal/beamcli/dobbyrelay.go` (the loop), `internal/relayengine/answerer_test.go:269`.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
