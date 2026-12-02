```yaml
lens: fix-consistency
outcome: reported
```

No findings.

- **F1 twins:** the fix touches `internal/weaverengine/record.go:98` and `internal/weaverengine/run.go:449-451`. I found no sibling reader of a Weaver batch record's `Status` that disagrees with it.
  - `run.go:607` (`doneBatches`) reads terminal `done` only.
  - `verify.go:277` and `resume.go:226` read fixer records, not batch records.
  - The `runplan/progress.go:22` comment ("empty while an attempt runs, `DigestStatusWaiting` while it waits on the parent") matches what Weaver now writes.
- **Clear and set agree:** the set in `endAttempt` is paired with the clear in `runBatch` before each new attempt, so a resumed Weaver batch draws as running again.
- **Docs and help:** the `docs/overview.md` addition (the line after "time in stage and last pass") and the `internal/beamcli/cli.go` `Long` help both match the batch lines `DobbyLines` draws. A grep for `asks the parent` turned up no other doc or help text about the batch lines that needs the same edit.

Calls made:
1. `grep` of `Record.Status` and `Status` comparisons across `weaverengine`, `runplan` and `battencli`, plus `asks the parent` across docs, contracts and internal. It looked for other readers of the batch status and other docs listing the batch states, which my context lacked.

No throwaway repositories created.
