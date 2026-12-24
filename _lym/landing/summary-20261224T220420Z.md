# Correct comments that the code contradicts in four packages

Comments in `internal/kwinplace`, `internal/weaverengine`, `internal/yamlengine` and `internal/discussionparser`
said things the code does not do.
Each suspected comment was read against the code, and the false ones now say what the code does.
Only comments change: no code line, test or message differs.

The corrections a reader of these packages is most likely to rely on:

- `kwinplace`: with placement off, a window without a home does take the desktop it opened on as its home.
  Only a window left in place because its parent orch's window was not found takes none.
- `kwinplace`: an error from `Retile` rules out placed windows only when it comes from the screen, the lock or the first query.
- `weaverengine`: `Reset` can refuse after it has stopped strands,
  and it finishes an earlier reset whenever that reset's marker stands, also with nothing left to commit.
- `weaverengine`: a verify whose only findings are budget findings can merge the parent and run again before it halts.
- `weaverengine`: `RunDeps` names every seam that may be nil.
- `yamlengine`: `SetValues` and `SetSparse` write an open-map entry as a mapping or list when its value starts with `{` or `[`,
  and a key an open map or a per-name map takes is known.
- `discussionparser`: `WriteCarryOver` adds or drops one blank line before the entry it writes or removes.

## Design decisions

- A false statement repeated in a nearby comment is corrected there too,
  such as the rule in `RecordMovedHomes` and the package doc on when a window keeps its home,
  the entry form in `SetSparse`, and `ResetResult.Finished`.
- These suspected comments hold and stay as they are:
  - `partsplice.go`: its header, and the carry-over blocks of `## Open risks`.
  - `homeread.go`: the `parentOf` line, which describes a parameter of the function below it.
  - `render.go`: the header is about what the attempt itself reads, and the prompt already carries the journal.
  - `record.go`: `outcomeFault`, and the journaling rule of `endAttempt`, which already says "when one parsed".
  - `reset.go`: `ReadPlanAt`, which names a plan file as a commit held it.
  - `state.go`: `LoadState` on unknown keys, since a save through `internal/state` keeps them in the file.
  - `follow.go`: a unit copied in from the template does carry none of the template's comments.
- No case was found where the comment is right and the code wrong.

No test was added, since no behavior changes.

## Merge danger

**Door:** two-way
**Blast radius:** comments
