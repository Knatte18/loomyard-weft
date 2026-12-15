# Open no console window for a root-driven beam's own run

A root-driven beam has no orch or dobby of its own, so nobody works in its reed session.
Its run still reached the `Open-Window` row, and a resumed run reopened the window, so console windows kept appearing and were closed by hand.

`batten.open_window` now reads as `false` for a root-driven beam's own run, whatever its config layers hold.
The row's entry gate does not hold, and the reopening of a resumed run runs no command.
`lym reed window` and `lym reed attach` still open a window on that worktree when the operator asks.

Closes #462

## Design

- The setting lookup the rows read through moves from `wire` into `rowSettings` in `internal/battencli/window.go`.
  It answers `false` for `batten.open_window` when `hubgeom.RootDriven` holds for the slug, and reads the task worktree's layers otherwise.
  Every other setting reads as before.
- The override sits in the lookup, not in the row, so both consumers of the switch agree: the `Open-Window` entry gate and `reopenWindow`.
- The board is read at each lookup, so a beam made self-driven after the run started reads its layers again.
- The root-driven check runs before the worktree is located, so a root-driven beam's run needs no task worktree to resolve the switch.
- `internal/battenshed/template.yaml`, `internal/battenshed/doc.go` and `docs/overview.md` state the exception.
- The `wire.go` entry in the file-length ratchet in `cmd/lym/filelength_test.go` drops from 1772 to 1764 lines.

## Tests

`TestWire_OpensNoWindowForARootDrivenBeam` in `internal/battencli/reopen_window_test.go` runs a wired run over a board entry that is root-driven and one that is not.
It checks the `Open-Window` gate and `reopenWindow`.
The root-driven run's gate does not hold and no command runs.
The self-driven run reads its layers, which the absent worktree refuses by naming the slug.

## To check by hand

Not run: `lym beam create` of a root-driven beam with `window_placement: next`, then a task run and a resume, to see that no window opens for the beam's own worktree.

## Merge danger

**Door:** two-way
**Blast radius:** battencli
