```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, tracing each function and branch the diff adds or changes.

**Per function or branch: the case I ran, and whether it is correct**

- `validateSlugIsFileName` (task.go:525). Ran `a/b`, `a\b`, `..`, `a..b` and `...`: each is refused. `.` and `c:x` pass. Correct for the rule as written.
- `ValidateEntrySlug` (task.go:535). Ran a slug over the length limit, `x/../y` and `RootSubject`: each is refused by its own rule, in the order length, file name, root. Correct.
- `NewTask`, reached through UpsertTask, UpsertTasksBatch and the MergeTasks create path. Ran `a/../../README`: refused before the task is built. Correct.
- `ApplyPatch` slug-change branch (task.go:650). Ran a patch whose slug equals the stored slug `x/../y`: skipped, so the entry stays patchable. The branch only runs when the slug differs, which no current caller does, because every caller indexes by the payload's slug. Harmless.
- `Store.Rename` (rename.go:78). Ran target `a/../../README`: refused. Ran source `x/../y` to target `fixed`: allowed. Correct.
- `plainDecisionFile` (decision.go:165). Ran `x/../y`: false, because Base differs. Ran `a\b` on Linux: true, and the record path stays inside the board dir. Ran `..`: true, giving `&lt;prefix&gt;..&lt;suffix&gt;`, which is in the board. Correct.
- `followDecisionRecords` rename branch with an unplain `renamedFrom`. It warns and moves nothing. It never joins the unplain `renamedTo`, which is already validated. Correct.
- `followDecisionRecords` removal branch with an unplain slug. It warns and skips, so the file outside the board stays untouched. Correct.
- `checkRenders` (board.go:286). Ran a stored note `x/../y` with a body: Render gives `&lt;prefix&gt;x/../y.md`, PathGuard refuses it, and the write returns before Save. Ran a stored note `a/b` with a body: PathGuard passes and RenderToDisk writes a subdirectory inside the board. Consistent. Render and RenderToDisk differ only in the discussed flags they pass and in beam modes, and neither changes file names, so the check before the save and the render after it agree on names.
  - Ran a create of slug `c:x` with a body, assuming an empty design prefix (I did not check the prefix): checkRenders refuses it before the save, which is correct. But the message says "rename or remove the entry whose slug names that file" for an entry the board never stored (NIT).
- `boardCriticalSectionRollingBack` failure paths after Save. A RenderToDisk disk error still returns through `rolledBack` with the write saved. That is unchanged and outside this lens.
- `replayRun.addEntry` slug check (replay.go:693). Ran `x/../y`: refused, recorded in `refusedAdds`, and later dependents are refused. Origin is untouched. Correct.
- `replayRun.removeEntry` (replay.go:788):
  - Removal of project `p` with open member `a`: refused. Correct.
  - Removal of `b`, named in `p.order` and in run-held `c.ahead_of`: both lists are stripped on clones. `cloneTasks` clones Order and AheadOf (runlock.go:283-284), so origin's slices are not aliased. `checkRunLocks` passes. Correct.
  - Removal of project `p` where the same commit also removes its open member `a`: wrong, see finding 1.
- `Run` exit (run.go:182-200):
  - Normal exit: Shutdown waits, Release runs, and `serveErr` is ErrServerClosed, so Run returns the Release result, nil on success. Correct.
  - Release fails: the error is returned and the drain has already run. Correct.
  - A stalled body past ShutdownBound: Close closes the connection, the handler's body read fails and the handler returns. Correct.
  - A handler blocked in the board write section past ShutdownBound: Close does not wait for handlers, and the lock is released while the handler still runs. See finding 2.
  - ShutdownBound of 0: Shutdown expires at once and every request in flight is closed. Both constructors set it (serveopen.go:117 and the run_test fixture), so no current caller hits this. The exported `Options` leaves it unchecked.
- `ReadTimeout: opts.ReadBound`. With ReadBound at 1m against a 25s long poll, the long poll answers before the deadline. When the deadline passes during a handler, net/http's background read cancels the request context, so the doc's "must exceed PollBound" is real and nothing enforces it. Both callers comply.
- `applyWrite` (write.go:122):
  - View fails: returns nil, a warning and nil error. Correct.
  - Entry missing from the view (a project): same answer. Correct.
  - Normal: returns `&amp;written`. Correct.
  - Refusal: returns nil, "" and err. Correct.
  - The `err` shadowing in `if err := checkRequest` is local and the named `err` is reassigned correctly.
- `serveWrite` (server.go:327). err nil with entry nil answers 200 with `{ok, warning}`. err nil with an entry answers 200 with the entry. Otherwise it keeps the old path. Correct.
- `board.html` `send`. An ok answer without an entry skips applyEntry. A create sets `expanded[slug]` for an entry that has not arrived yet, and the next board read brings it. Correct.

**Findings**

1. **LOW, design.** `internal/boardengine/replay.go:804`. A replayed commit that removes a project and its open members in one write gets the project's removal refused. Removals replay in parent file order (replay.go:545-548), and a project usually sits before its members. So `checkRemovedProject(before.Slug, after)` judges a state in which the members' removals have not been applied yet. A direct write judges the final state, so it accepted the same removal (project.go:46-53). MergeTasks removes several slugs in one write (store.go:1257). The result is a spurious "open members" refusal of a removal that landed locally: the project stays on origin and its members are gone. Fix: judge removed projects against the commit's final entries, or apply the commit's removals before the project check. Evidence: replay.go:545-548, replay.go:803-807, project.go:58-76.
2. **LOW, design.** `internal/boardserve/run.go:190-196`. Once ShutdownBound passes, `httpServer.Close()` closes connections but does not wait for handler goroutines. A handler blocked in the board write section, which never reads the connection, keeps running, and Run then releases the server lock and returns. That is the record's harm of a board write running in a process whose lock a new server may hold, bounded now rather than removed. The Run doc's "Only then does it release the lock" holds for connections, not for handlers. Evidence: run.go:186-196 (Close does not wait on handlers), board.go:141 (the write-lock acquire inside the handler).
3. **NIT, design.** `internal/boardengine/board.go:293`. The refusal names a way forward, "rename or remove the entry whose slug names that file", that cannot be taken when the refused write is the create of that entry. That happens with a slug ValidateEntrySlug admits but PathGuard refuses, such as `c:x` with a body under an empty design prefix (the prefix was not checked). Evidence: board.go:291-294, fsx.go:32-34, render.go:1105.

No throwaway repository was created.

Tool calls:
1. grep `cloneTasks` and `beginDrain`: to check whether the replay strips order and ahead_of on clones, and how the drain wakes long polls. Neither definition was in context.
2. grep the replay call sites: to find the order in which changes are applied. The apply loop was not in context.
3. Read replay.go:505-559: the loop that orders adds, changes and removals.
4. grep removal callers: to find writes that remove several entries in one write (MergeTasks), for finding 1.
