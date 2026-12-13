```yaml
lens: fix-code-consistency
outcome: reported
```

Checked the fix change set for consistency with its surroundings. Four stale siblings, all LOW. No set was left unchecked.

1. **LOW** — `internal/boardcli/cli.go:1077` (F8 set)
   - The `list --text` help still says `"after <slugs>" naming the dependencies not yet met`.
   - The cell names another hub's entry as `ten:T3`. F8 fixed only the same sentence in `internal/boardcli/doc.go:73`.

2. **LOW** — `internal/dobbyengine/view.go:73` and `internal/loomshed/dependencyawait.go:87` (F11 set)
   - `WaitingTask.Dependencies` still reads "the slugs of the entries it depends on that are not done".
   - `Pending` still reads "returns the slugs of the dependencies of the run's board entry … still pending".
   - Both can carry `<hub shortname>:<slug>`: `Pending` is fed by `board.Dependencies(entries).Pending` (`internal/loomcli/aheadwiring.go:177`), and pending dependencies come from `dependencies.Pending(task)` (`internal/battencli/dobbyreads.go:730`). I did not trace the line that fills `WaitingTask.Dependencies`.

3. **LOW** — `internal/battencli/dobbyreads.go:695` (F1)
   - The comment says a wait is pending "until the record of those entries beside the board holds it done".
   - The record is now in `board.json`, and only the unread marks sit beside the board.

4. **LOW** — `internal/boardengine/doc.go:133` (F1)
   - "board.json carries two more top-level records, `machines` and `holds`" is now incomplete, since it also carries `foreign_waits`.
   - The `# Replay` section also says nothing about the new merge of `foreign_waits`.

Tool calls:
- Grepped dependency-judging call sites; my context did not list the callers outside `boardengine`.
- Grepped for stale slug, note and section-order wording; my context held only the named sites.
- Grepped docs and contracts for cross-hub wait wording; my context had not listed them.
- Grepped for other readers of `board.json` top-level keys; my context showed only `store.go` and `replay.go`. No finding.
- Read the sibling comments in `view.go`, `dobbyreads.go`, `dependencyawait.go` and `orch-role.md`; those lines were not in my context.
- Grepped the `cli.go` help and the section-order and record-count wording; my context held only part of `cli.go`.

I created no throwaway repositories.
