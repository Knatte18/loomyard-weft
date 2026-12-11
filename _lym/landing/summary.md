# Return the board's post-save render warning from board writes

A board write that saves `board.json` but then fails to write the board files only logged a warning.
The JSON output of `lym board` had no `warning` key for it, and the board web server's page showed nothing.
The write now returns that warning too, with the render's cause and `lym board rerender` as the way to write the files.

- These `lym board` verbs print it under `warning`: `upsert`, `upsert-batch`, `merge`, `promote`, `set-deps`,
  `set-status`, `remove`, `rename`, `queue`, `intake import` and `prune --apply`.
- The web server answers it under `warning` for create, edit, promote, release, draft and undraft.

## Design decisions

- The write still succeeds, since a retry would meet an entry that is already saved. The log line stays.
- `boardCriticalSection` and `boardCriticalSectionRollingBack` return the warning as a separate string.
  `WriteReport`, `UpsertResult`, `PromoteResult`, `RenameResult`, `PruneResult` and `ImportResult`
  carry it as `RenderWarning`.
- `SetDeps` now returns its `WriteReport`, and `SetStatusReleasingProject` and `MoveInQueue` return the warning
  as an added value.
  `RemoveTaskReporting` is new, and `RemoveTask` keeps its signature.
- When `rename` saves the entry but fails on its decision record, the warning is a field of the error output.

## To check by hand

- Not every write built on `boardCriticalSection` in `internal/boardengine` returns the warning.
  `SetStatus`, `SetRunStatus`, `MakeSketch`, `StoreDecisionRecord`, `FileRaddle`, `EndRaddleEntry`, `EndBeam`
  and `RewriteEntrySettings` still drop it, as do `UpsertTask`, `RemoveTask` and `FileFrontTask`.
  Only the log line records it for these.
  Some of their callers print JSON of their own, such as the filing in `internal/retrocli`.
  Check that this limit is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** board
