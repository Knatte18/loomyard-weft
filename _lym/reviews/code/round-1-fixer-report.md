---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed IsSketch-only check misses a discussed note whose record is stored but whose sketch label a note write dropped, which the engine also promotes to raddle (internal/boardengine/store.go:970-972). The handler now drops depends_on for a discussed note (entry.DecisionFile set) whose record is stored, per Board.DecisionRecord, or which carries the sketch label, matching the engine's raddle rule."
---

# Round 1 fixer-report

F3 is `decision`-class and went to the parent; it is left out here.

## Changes

- **F1** (`45d70077e`): `internal/boardengine/board.go` adds the unexported marker `rerenderOnly`.
  `Rerender` returns it, and the write's render branch returns `render: <err>` for that marker.
  Every other write keeps the `logger.Warn`.
  The doc comments of `Rerender` and `boardCriticalSectionRollingBack` now say a rerender returns its render's error.
  `TestRenderFailureAfterTheSaveKeepsTheWrite` asserts that `b.Rerender()` fails while `Home.md` is a directory.
  Red-checked: with `Rerender` put back to `nil, nil`, the test failed at `board_test.go:158` (`Rerender() error = nil; want the render's error`).
- **F2** (`767572b46`): the promote help's last example now uses note handle `B4`, and the `"depends_on"` field line adds "a Sketch takes none".
- **F4** (`3c4e6e440`): `contracts/orchrole/orch-role.md` drops the hold ", once what it waits for has landed".
- **F5** (`f892ebd35`): the raddle upsert in `sketchRefusedNotice` now also sets `"depends_on":[]`.
- **F6** (`3ba144208`): `repointDependents` drops an open raddle task's dependency on the run's entry and adds no sink parts to it.
  Other dependents still move onto the sinks.
  Added the regression subtest `TestFileRaddle/AnOpenRaddleTaskDropsItsWaitOnTheRunEntryInsteadOfTakingTheParts`.
  Red-checked: with the raddle branch emptied, it failed at `raddlefile_test.go:435` (`splitter depends_on = [plan-a other]; want [other]`).
- **F7** (`d3200b7cc`, then `850752019`), fixed differently: the web promote passes `[]string{}` as depends_on when the engine will make the note a raddle task.
  That is a discussed note whose record is stored, read through `Board.DecisionRecord`, or one carrying the sketch label.
  Every other note keeps nil.
  The first commit carried out the proposal as written (sketch label only), and the self-check's fix widened it.

The tier0 gate passed for `./internal/boardengine`, `./internal/boardserve`, `./internal/loomcli` and `./internal/boardcli`, and again for `./internal/boardserve` after the self-check fix.
`lym loom lint-comments` passed from merge base `bbd12c572`.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, LOW: the F7 web promote kept depends_on for a discussed note with its record stored and no sketch label. Fixed with my own change (`850752019`), merged with the duplicate below. The lens's suggested engine option was not taken: the existing `Board.DecisionRecord` gives the handler the same rule without changing the engine.
- fix-code-consistency, LOW: the same F7 gap, a duplicate of the fix-proposal finding. Fixed by `850752019`.

## Disputed

None.

## Deferred

None.

## Rulings

None.
