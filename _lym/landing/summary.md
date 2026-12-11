# Refuse depends_on on raddle tasks; keep a write whose render fails

Two board fixes.

**A raddle task waits on nothing.**
A raddle run only splits a decision record into tasks and reads the board as it stands,
yet the `ly:board` skill and the autonomy kind notice told the orch to promote a Sketch with `depends_on`,
so a raddle task sat waiting on unrelated tasks.
Now the board refuses any write that gives an open raddle task a `depends_on` slug it did not hold before the write:
a promote, `set-deps` or upsert alike.
The parts the raddle run files carry the waits instead.

- `checkRaddleWaits` (`internal/boardengine/sketch.go`) runs in `boardCriticalSectionRollingBack` beside the other pre-save checks.
  A wait the task already held is left alone, so an existing raddle task with a wait is not stuck: a write adding none passes.
  Its refusal names the way forward, `"depends_on":[]`, for a Sketch whose note carries a `depends_on`.
- `repointDependents` drops an open raddle task's wait on the filed run entry instead of moving it onto the sink parts,
  so filing a raddle run is not refused by the new check.
- The web promote passes an empty `depends_on` for a discussed note whose record is stored or that carries the sketch label,
  so the note's own waits do not trip the refusal.
- `sketchRefusedNotice`'s raddle upsert now carries `"depends_on":[]`.
- The promote help in `internal/boardcli/cli.go`, the board skill, `orch-role.md` and `autonomy-kind-notice.md`
  now say to promote a Sketch with no `depends_on`; the texts that asked for one are gone.

**A render failure after the save returns the saved write.**
`RenderToDisk` writes the board files after `store.Save`, so a disk failure there used to return an error for a write whose board.json and decision records had already changed;
a retry then met "already exists" or "not found".
Now such a write returns its result and logs a warning naming `lym board rerender`.
`Rerender` returns a `rerenderOnly` marker from its mutation, so its own failed render is still returned as an error:
it changed nothing, and its caller must learn the files were not written.
This also changes `RewriteEntrySettings`: only an `afterSave` failure puts board.json back now, not a render failure.
`TestRenderFailureAfterTheSaveKeepsTheWrite` makes the README path a directory and asserts the upsert succeeds, the entry stays saved, and `Rerender` fails.

## To check by hand

- The post-save render warning reaches only stderr and the trace through `logger.Warn` (`internal/boardengine/board.go`, the `RenderToDisk` branch).
  No `WriteReport`, `PromoteResult` or JSON `warning` key carries it, so a caller reading only the write's output sees success with stale board files.
  This is accepted for now; carrying the warning in write results is filed as the follow-up note `board-raddle-wai-followup-38217f`.

## Merge danger

**Door:** two-way
**Blast radius:** board
