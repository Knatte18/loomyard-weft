```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens. For each state the record's decisions introduce or change, trace the code paths that already write, reset or read it.

**Paths traced, per decision**

- **D2, promotion "released":** the board's draft rule sets `draft` on every task with an empty status after each mutation, promotes included (`internal/boardengine/doc.go:272`, `:273`). **Breaks.**
- **D2, run-agent `lym board promote`:** `checkTaskCreation` refuses it (`internal/boardengine/taskguard.go:21-37`). Survives.
- **D2, `IsSketch` on a promoted task:** it already requires kind note (`internal/boardengine/sketch.go:35-37`). Survives.
- **D9, Sketch made done inside a run-held write:** `scopeChanged` ignores Status (`internal/boardengine/runlock.go:185-193`). Survives.
- **D9, Go board write carrying no strand name:** `OpenHub` never sets `StrandName`; only boardcli fills it from the env (`internal/boardengine/config.go:249-258`, `:57-59`). Survives.
- **D9, the raddle agent's own `lym board upsert` of a task:** refused by `checkTaskCreation`. Survives.
- **D9, filed tasks "released":** they hit the same draft rule as D2 (`doc.go:272`). **Breaks.**
- **D9, later run status writes through `SetRunStatus`:** batten's seam and loom's seam both skip a done entry (`internal/boardengine/board.go:199-206`, `internal/battencli/commitstatus.go:143`, `internal/loomcli/wiring.go:202`). Survives.
- **D9/D10, `MakeSketch` finish:** skips a done entry (`sketch.go:74-78`). Survives.
- **D9, `batten cancel` and pair-teardown status writes:** both go through `SetStatus`, which has no done skip (`internal/battencli/cancelcmd.go:315`, `internal/pairteardown/claim.go:171-176`). The record is silent. **Breaks, at the edge.**
- **D9, `landingdeps` `MarkTaskDone`:** reached only from a Finalize row, and raddle has none. Not on the path.
- **D8, `revised` stamp of a weighed note the operator promotes:** a promote keeps the note's dates (`doc.go:149`, `internal/boardengine/dates.go:21`, `:44`). **Breaks.**
- **D8, "created after that point" for a note promoted after the check:** the promote keeps the old created date. **Breaks.**
- **D3, darn's Record-Write row:** it exists (`contracts/recipes/darn-recipe.yaml:75`) and today renders from the body (`internal/loomshed/recordwrite.go:24-25`). Survives as a stated change.
- **D12, `Result.Usage` read only on `OutcomeDone`:** `internal/shuttleengine/wait.go:1931`. D12 changes this. Survives, since the new fields are added and `Fresh`/`CacheRead` stay for `roundusage` and the report readers.
- **D12, commit of `_lym/usage/` session files:** batten's commit pathspec is a closed list that does not hold them (`internal/battencli/commitstatus.go:81-97`). **Breaks.**
- **D13, reading landed runs' usage after teardown:** the record names no source. The only archived-tree reader decodes past parent-review records (`internal/reportengine/archivedrecords.go:1-2`). **Breaks.**

**Findings**

1. **BLOCKING** · design · `decision-record.md` D2 and D9 step 3 (filed tasks released) · The board's write critical section makes every new task `draft`, a promoted note included. So D2's "promoted entry is released" in one write and D9's released filed tasks cannot come from the write as stated.
   - The record names no second release write, as fronttask's `Release` does through `SetStatus(slug, nil)` (`internal/fronttask/hub.go:45`).
   - It also names no change to the draft rule, and does not bound that bypass of the "nothing starts until released" guard.
   - D2's acceptance criterion "a released task … in one write" contradicts the board's one draft rule.
   - Evidence: `internal/boardengine/doc.go:272-273`.

2. **MEDIUM** · design · `decision-record.md` D8 · A weighed note the operator promotes after the check keeps its `revised` stamp, because a promote keeps the note's dates. It passes the first bullet although it is now a task that may overlap the Sketch's packages.
   - A note not in `board_checked` that the operator promotes after the check also keeps its old created date. So "no task or project created after that point" misses it even when it carries the Sketch's module label.
   - Evidence: `internal/boardengine/doc.go:148-149`, `internal/boardengine/dates.go:21`, `:44`.

3. **MEDIUM** · design · `decision-record.md` D12 and D13 · D12 writes per-session files under the run's tracked `_lym/usage/` but names no writer that commits them.
   - Batten's run commit pathspec is a closed list without them, so a file written at a stuck or halted end, or by a fork or gate fixer, can stay uncommitted.
   - D13 reads "the usage records of landed runs" but does not say where they are read once teardown archives and deletes the run's weft branch.
   - Evidence: `internal/battencli/commitstatus.go:81-97`, `internal/reportengine/archivedrecords.go:1-2`, `PATTERN-push-both-sides`.

4. **LOW** · design · `decision-record.md` D9 Bound ("the run's later status writes skip it") · The bound holds for the `SetRunStatus` paths only. `batten cancel` and pair teardown's board claim write through `SetStatus`, which skips no done entry, so either can put a status back on the done Sketch (recipe `raddle`, label `sketch`).
   - If the status written is empty or draft, the Sketch reads as a raddle task again.
   - The record does not say whether teardown's claim runs on the raddle pair before Land prunes the entry. That ordering is unverified.
   - Evidence: `internal/boardengine/board.go:192-197` against `:199-206`, `internal/pairteardown/claim.go:171-176`, `internal/battencli/cancelcmd.go:315`.

Not raised: a `_lym/usage/run.json` (`recipe`, `profile`, `stored_record`) already exists in this worktree, but no code in this tree writes it, so it supports no finding.

**Tool calls**

1. Searched `_lym/usage`, `OpenHub`/`StrandName`, the darn rows, `landingdeps` `MarkTaskDone` and `SessionUsage` field readers: the manifest held none of their writers.
2. Searched the writer of `run.json`, the source of `ApplySkipEnv`/`StrandName` and the teardown claim callers: needed to tell where the board strand name comes from.
3. Searched for `stored_record` and the usage dir in `internal` and `cmd`: needed to find the existing usage file's writer.
4. Checked the installed `lym` binary for usage strings: same question.
5. Read the `archivedrecords.go` header, `battenRunCommitPaths` and the board draft rule: needed for D12/D13 persistence and D2/D9 release.

I created no throwaway repositories.
