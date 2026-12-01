# config: write files atomically; farm listener keeps its last config

A reader that loads a module config while `lym config` writes it could see a truncated file and fill every missing key from the template.
For `gate.yaml` that reads as `gate.farm.enabled` false, so a live farm listener drained and was replaced by one the farm had not yet redialled.
This change closes the window on both sides.

Closes #345

## What changes

- Every file `internal/configengine` writes now goes through `fsx.AtomicWriteBytes`, a temporary file in the same directory renamed over the target.
  That covers `Set`, `Unset`, the scaffold of an absent base, and the restore writes in `Edit` and `EditPath`.
  Before, each used `os.WriteFile`, which truncates before it writes.
- `Unset` no longer leaves a zero-length file when it removes the last key.
  It writes one comment line instead: `SparseBaseHeader` for a sparse hub base, a new `emptyLayerComment` for any other layer.
  A zero-length file is what a reader sees mid-truncation, so the two must stay distinguishable.
- The farm listener in `internal/gatecli` treats an empty, whitespace-only or unloadable gate config file as unreadable and keeps the config it last read.
  An absent file already failed the load, so the listener kept its config then too.
  The re-read before each drain decision is `rereadListenerConfig`.
  It checks the files before the load and again after it, to narrow the window of a file truncated in between.
- `gate farm listen` refuses to start when a gate config file is empty, and says to re-run, or to write a key or comment into the file if it stays empty.
  Starting from an empty file would load the template and report the farm off.

## Design decisions

- The listener check complements the atomic write; it does not replace it.
  A writer that renames a file into place leaves no window.
  One that truncates in place, such as an editor's save, can still land between the second check and the load; the doc comment on `rereadListenerConfig` says so.
- `Unset` picks the comment by layer rather than always using one text, so a hub's sparse base keeps its established header.
- The package docs of `configengine` and `gatecli` state the new behaviour.

## Tests

`set_test.go` and `edit_test.go` pin that the writes replace the file through a rename, that `Unset` leaves a comment line for the sparse base and for the other layers, and the empty machine file and JSON-entries cases.
`farm_test.go` adds `TestRereadListenerConfig`, which covers the listener keeping its config across an empty, whitespace-only, unparseable, empty-machine-file and comment-only-machine-file gate config.
The refusal at listener start and the absent-file case have no test of their own.
The absent file is handled by the existing `LoadConfig` returning `ErrConfigAbsent`.

## Merge danger

**Door:** two-way
**Blast radius:** config
