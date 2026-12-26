# Confirm a startup gate only when its caret is on the accepting option

A real Claude Code session could quit at launch with "Claude Code didn't start because this folder isn't trusted."
The accept sequence sent the caret move and Enter from one pane capture, so a lost arrow key left Enter to confirm "No, exit".
The lost key is inferred from the last pane, which still showed the caret on "No, exit"; nothing records the key itself.

`TrustDismissSequence` now returns one key per capture: Up or Down while the caret is off the accepting option,
and Enter alone once a fresh capture shows the caret on it.
A lost move is sent again at a later startup probe, within the same startup deadline.
The Claude and Codex engines both follow this rule, since Codex could likewise confirm "Quit".

## Design decisions

- Between keys, the dismissal gap now spaces two confirmations with no caret move between them.
  Caret moves are never held back, and neither is the Enter that follows a move.
  The gap remains the ceiling of the startup probe's backoff.
- `Runner.AcceptStartupGate` plays one step per call and returns true only when it confirmed the gate.
  A caller calls it again on false while the gate stands.
- The settle pauses after caret moves are removed from both engines, since each move is now a sequence of its own.

## To run

`TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` was not run, and this change edits its ratchet entry for `internal/shuttleengine/wait.go`.
Run it with `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
