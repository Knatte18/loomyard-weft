---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The window command is skipped for a placed window as proposed, but the skip is gated on a new flowRun.applied, set once the apply succeeds, not on placedOn, which stays empty when the record after a successful apply fails and would run the command on a window already in the grid."
---

## Changes

- **F2, fixed differently** (c4ff202d7, 1381cf2ee).
  `Flow.Place` returns its warning without calling `afterPlace` for a window the apply moved into a grid.
  A window left where it opened, a mode of off, a failed apply and a window that never appears still get the command.
  - Proposed and not made: gating on `run.placedOn != ""`.
    `placeLocked` sets it only after `run.record` succeeds, so a failed record would have run the command on a moved window.
    `AFailedRecordRunsNoCommandForAWindowMovedIntoTheGrid` in `internal/kwinplace/flow_test.go` pins that case.
  - Docs updated: `internal/kwinplace` (`doc.go`, `flow.go`), `internal/desktophook` (`window.go`, `template.yaml`), `internal/reedcli` (`window.go`, `placewindowchild.go`, including the hidden verb's short help), `internal/machinecli/doc.go` and `docs/overview.md`.
  - `_lym/landing/summary.md`: the design decision that left the command running is replaced; `lym loom validate-description` ran clean after the edit.
  - Comment line breaks in `internal/desktophook/window.go` and `internal/kwinplace/doc.go`, and the matching sentence in `docs/overview.md`, were then rewritten as one sentence per line.
  - Tests: the `TestFlow_Place` rows that expected a command for a placed window now expect none.
    The checks that the entry is settled and the placement lock free when the command runs moved to rows whose window still gets the command.

## Self-check

- fix-code-correctness, LOW, `WhenPlaced` doc omits that the window must be recorded: fixed as proposed.
- fix-code-correctness, LOW, an apply that fails after moving the window still runs the command: fixed differently.
  The code cannot tell from a failed apply whether the window moved, and skipping the command for every failed apply would drop it for windows left where they opened.
  `Place`'s doc comment now says a failed apply counts as no move.
- fix-consistency, LOW, `WhenPlaced` doc and the watch sentence in `internal/kwinplace/doc.go`: fixed as proposed.
- fix-proposal, LOW, same failed-apply case: merged with the fix-code-correctness finding, fixed differently.
- fix-affected-set, MEDIUM, `WhenPlaced` doc: merged, fixed as proposed.
- fix-affected-set, LOW, stale file header of `internal/kwinplace/flow.go`: fixed as proposed.

## Verification

- `lym gate test` on `internal/kwinplace`, `desktophook`, `reedcli`, `machinecli` and `configreg` passed after the F2 change (tier0: 652 passed, 0 failed, 35 skipped).
- `lym gate test ./internal/kwinplace` passed after the self-check edits (190 passed, 0 failed, 3 skipped).
- A later check refused two comments for their line breaks; both are rewritten.
  `lym gate test ./internal/desktophook ./internal/kwinplace` was run after that repair and passed.
- The integration-tier tests of `internal/reedcli` were not run.

## Disputed

None.

## Deferred

None.

## Rulings

None.
