```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced every function and branch the diff adds or changes.

**Case list**
- `boardCriticalSectionRollingBack`, render branch, ordinary write (`UpsertTask`) with `RenderToDisk` failing on a directory at `Home.md`. The write returns its result, records its event and starts the sync. Correct.
- Same branch with a partial write: `RenderToDisk` (render.go:41–52) writes the files in map order until the first failure. It skips the stale-file removal and `writeRenderManifest`, so the old manifest stays. The next good render overwrites the files and cleans up. No inconsistent state. Correct.
- Same branch reached from `Rerender` (board.go:479–484), whose only job is the render. The write lock and load succeed, then `RenderToDisk` fails. The error is now logged and dropped, so `Rerender` returns nil. **Wrong.** See F1.
- Same branch reached from `refreshBoardAfterWrite` (configcli.go:840–855). The render error never reaches its own warn branch, but the engine's warning still gets out. Correct apart from F1's root cause.
- The `rolledBack` closure: `afterSave` fails, rollback is non-nil, and both errors come back joined. When the render fails instead, no rollback runs, which matches the new doc. Correct.
- `DecisionRecordError` returned after a render failure: `recordErr` is still returned with the result. Correct.
- `checkRaddleWaits`, ten inputs:
  - `after` raddle task with nil or empty `DependsOn`: allowed. Correct.
  - Promote a Sketch note holding `["dep"]` with `dependsOn` nil: the task is raddle in `after` but was a note in `loaded`, so it is refused. Correct by intent.
  - CLI `"depends_on":[]`: `dependsOnList` (cli.go:676–692) returns a non-nil empty slice, which replaces the note's own and is allowed. Correct.
  - `set-deps` on an older raddle task already waiting on `[a,b]`, giving `[b,a]` or `[a]`: allowed. Correct.
  - `set-deps` giving `[a,c]`: refused, and the message names `c`. Correct.
  - Rename of the dependency `a` to `b`: `renameSlug` rewrites `loaded` depends_on (rename.go:108–112), so it is allowed. Correct.
  - Rename of the raddle task itself: `loaded` is renamed too, so it is allowed. Correct.
  - Reopen of a done raddle task with deps: `before` is raddle and holds them, so it is allowed. Correct.
  - Upsert changing a waiting darn task's recipe to raddle: refused. Correct by intent.
  - Raddle filing (raddlefile.go:227–234) where another open raddle task depends on the run's entry: its depends_on is repointed onto the sink parts, so it gains slugs it never held. The whole filing write is refused. **Wrong.** See F2.
- `TestRenderFailureAfterTheSaveKeepsTheWrite`: it fails before the save on the merge base and passes after. It still checks what its name says. Correct.

**Findings**

1. **F1. MEDIUM, design.** `internal/boardengine/board.go:271-275` (with `Rerender` at board.go:479-484).
   - A failed `RenderToDisk` no longer returns an error, so `Rerender` reports success when the render it exists for failed.
   - `lym board rerender` (`internal/boardcli/cli.go:440-443`) prints `outputSuccess` and exits 0. Its only signal is a stderr warning telling the caller to run `lym board rerender`, which is the command that just "succeeded".
   - The remedy the warning names cannot report its own failure. A caller scripting a retry loop cannot tell when it has worked.
   - Fix: return the render error when the write changed nothing, as `Rerender`'s write does, or have `Rerender` check the render itself.

2. **F2. LOW, design.** `internal/boardengine/sketch.go:140-158` (`checkRaddleWaits`), reached through `internal/boardengine/raddlefile.go:227-234`.
   - Filing a raddle run's parts repoints every open dependent of the run's entry onto the sink parts.
   - A raddle task stored before this rule that waits on that entry gains part slugs it never held. The filing write is then refused for a wait the task already had, in another form.
   - The board can only hold such a task from before the rule. The whole filing fails, and the refusal names an entry other than the one being filed.
   - Fix: treat a repoint of a wait the task already held as no new wait. For example, skip the check for deps that came from the run entry's repoint, or have filing drop the repointed wait on an open raddle task.

Tool calls:
- Read `RenderToDisk` (render.go) and promote's `depends_on` parsing (cli.go:255–290), to judge partial-render state and nil versus empty `depends_on`. Neither was in the context.
- Read `dependsOnList` (cli.go:676), to confirm that `"depends_on":[]` reaches `PromoteTo` as a non-nil empty slice.

I created no throwaway repositories.
