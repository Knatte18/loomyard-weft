```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the round-1 change set.

**LOW: the F8 help change has an unchanged twin in `internal/battencli/cli.go`** (file-header comment on the dobby section, lines about 64-71).
- It lists the same task-line texts as the `lym beam status` help.
- It still reads "waits on, followed by … open dependencies; another machine's ownership; … `beam.max_runs`; and `beam.hub_max_runs`", with no "unless it may start ahead of them" and no "runs ahead of their dependencies at `beam.max_runs`" hold.
- It describes "`ready to start`, with the last refused start's text" and omits the "ahead of dependencies …" suffix that `dobbyTaskWait` draws (`internal/battencli/overviewdobby.go:146-147`).
- `git diff main...HEAD` shows the branch never touched this file.

**LOW: the `planAheadRuns` doc comment does not name the new owned-elsewhere exemption** (`internal/dobbyengine/starts.go`, above `func (d *daemon) planAheadRuns(current State)`).
- It still reads "the listed runs countsAhead counts, plus the plan-ahead first passes that left no run yet", and says nothing about `current` or the exemption.
- F4's `fix` asked to update both doc comments to name it; only the `countsAhead` comment was updated (plus `startReady`'s and `doc.go`).

**LOW: `docs/overview.md:888` still describes the front task as starting "past `beam.max_runs`" with no qualification.**
- The changed `BuildView` doc, `startReady` doc and `dobbyengine/doc.go` now all say the plan-ahead bound, which is `beam.max_runs`, still holds a front task that would start ahead of its dependencies.

Tool calls:
- grep for twin phrasings ("open dependencies", "past beam.max_runs", "under either cap") across code, contracts and docs: my context did not show other sites that describe these lines.
- `sed` of `internal/battencli/cli.go` lines 55-90, with a branch diff stat for that file: my context had never shown it.
