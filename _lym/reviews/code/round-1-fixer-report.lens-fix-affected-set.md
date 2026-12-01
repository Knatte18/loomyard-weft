```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the fix covered every member of each set behind the findings.

**Unchecked findings:** none that has a set premise went unsearched. F1, F4, F2 and F8 were rerun by search. F7 and F9 were checked from context, and I found their sets covered. F3, F5, F6 and F10 name specific coverage points, all of which have a row.

**Findings:**

1. **LOW: F8 changed text, `internal/beamcli/cli.go` status `Long`.**
   - A second list of the same dobby task-line wording was left stale.
   - The doc comment at `internal/battencli/cli.go:66-71` says a task line reads `ready to start`, with any refused start, or `waits on` followed by "open dependencies; … `beam.max_runs`; and `beam.hub_max_runs`".
   - It names neither the ` ahead of dependencies …` ready line (`overviewdobby.go` `dobbyTaskWait`) nor the `runs ahead of their dependencies at beam.max_runs` hold, and it lists open dependencies without the exception. F8 added all three to the beam status help only.

2. **LOW: F2 changed text, the `BuildView` doc, the `startReady` doc and `internal/dobbyengine/doc.go` "The plan-ahead start".**
   - These now say the plan-ahead bound holds an open front task.
   - `docs/overview.md:888` still says a front task is the one dobby "starts first, past `beam.max_runs`, while no other task of that worktree starts", with no mention that the plan-ahead bound, which is counted against `beam.max_runs`, can hold it.

**Sets found complete:**
- **F1:** the only `"approve_seam"` literal left in production Go is the constant's declaration.
- **F4:** `countsAhead` has two callers, `planAheadRuns` and `BuildView`, and both pass the state record.

**Tool calls (5):**
- `grep` for `"approve_seam"` in production Go: my context held only a slice of `entries_bouncer.go`.
- `grep` for the callers and `OwnedElsewhere` sites in `internal/dobbyengine`: my context lacked the other files in the package.
- `grep` for hold-list and front-task wording across `internal`, `docs/overview.md`, `contracts` and `pattern`: my context had no search for twin texts.
- `grep` of the `internal/battencli/cli.go` doc and the `dobbyTaskWait` call sites: my context had not shown that doc comment.
- `grep` of the `internal/battencli/overview.go` help and a `git log`/`diff --stat` on the battencli files: my context had not shown that help text. It is generic and needs no change.
