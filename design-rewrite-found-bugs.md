# Fix four small faults the comment rewrite turned up

`rewrite-found-bugs` · Task · bug, dobby, config, arbiter · running · Code-Burler-Review

## Goal

Fix four small faults that the comment rewrite turned up. Each was read in the code on 2026-12-25.

## Faults

- `planCellFold` in `internal/dobbyengine/autonomyfold.go`: a folded row whose name sorts before `note-to-task`, such as `darn-from-note` or `motif-from-note`,
  puts its verdict in `result` first, and the `default` case then overwrites it with the file's own `note-to-task` entry at that level.
  An `operator` verdict is lost to a looser one, though the doc comment says the strictest wins.
  Take the stricter of the two there as well, whatever order the names come in.
- `intakeStep` in `internal/dobbyengine/intake.go`: when the level read fails in the same pass that concludes an intake,
  the step returns before it sets `Triage.LineOwed`, and the record is already cleared, so the line is never owed.
  Set it whenever an intake was concluded, and still return the level error.
- `ValidateMachine` in `internal/configengine/layers.go`: it never checks the spec's `MovedKeys`,
  so an old key name in a machine override is refused as not in the template, with the advice to remove it.
  Refuse it as moved and name its new path, as `ValidateLocal` does; the way forward must be one that works for the machine layer.
  The comment on `refuseMovedKeys` in `config.go` already says that layer is checked.
- `arbiterRecipeDescription` in `internal/loomcli/arbiterprompt.go`: the `raddleFileEngine` case joins two sentences without a space.

## Tests

Add a case to an existing test for each of the first three; the missing space needs none.
