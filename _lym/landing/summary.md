# Carry the board's post-save render warning in write results

When a board write saves `board.json` but then fails to write the board files (README, project files, `board-data.js`, `board.html`), the write still succeeds, since a retry would meet the saved entry.
Until now the only trace of that failure was a log warning on stderr and in the trace.
A CLI caller reading the JSON envelope, and a Go caller such as the board web server, got no sign that the files were stale.

This change returns the warning in the write's result as well.

## What changed

- `boardCriticalSectionRollingBack` returns a third value: the render warning, empty when the render wrote the files.
  It still logs the warning.
  The text names the cause and the rerender verb that writes the files again.
  `boardCriticalSection` drops the value, so writes that return no report keep their signatures.
- `WriteReport`, `UpsertResult` and `PromoteResult` gain a `RenderWarning` field.
  `writeReporting` and `UpsertTaskWithRecord` fill it, so every write that already returns a report carries it:
  the upsert, the upsert with a record file, the batch upsert, the merge and the promote.
- `SetDeps` now returns its `WriteReport` in place of the bare sibling list, so it carries the warning too.
- The board CLI's `upsert`, `upsert-batch`, `merge`, `promote` and `set-deps` add the warning under the envelope's existing `warning` key, joined by newline with the other warnings.
  `set-deps` now emits that key; its help text and the other verbs' help text name the new warning.
- The board web server joins the render warning into the warnings a create, edit or promote answers with.
- The package docs of `boardengine`, `boardcli` and `boardserve` state the new warning.

## Design decisions

- **Scope: writes that return a report.**
  Status writes, removals, renames and the other writes with no report keep returning only an error, and still log the warning.
  Carrying it through those too would change each of their signatures and every caller for a case that the log already covers.
  This leaves the web server's release, draft and undraft without the warning in their answer.
- **The log line stays.**
  Callers that drop the warning, and writes with no report, still leave the trace a reader can find.
- **A rerender is unchanged.**
  It changes nothing, so its failed render is still returned as its error, not as a warning.

## Tests

- `TestRenderFailureAfterTheSaveKeepsTheWrite` now asserts that a write on a renderable board carries no render warning,
  and that the write whose README path is a directory carries a warning that opens with the fixed text and names `Home.md`.
- A new `TestCLI` step, `RenderFailureWarning`, runs `upsert`, `upsert-batch`, `merge`, `set-deps` and `promote` against a board whose README path is a directory.
  Each must exit 0 with the render warning under `warning` beside its usual field.
- `TestWriteSiblings` reads the siblings from `SetDeps`'s report.

## Merge danger

**Door:** two-way
**Blast radius:** board
