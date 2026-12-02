```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1, F2 and F3 proposals the fixer carried out as proposed (fix-proposal lens).

no findings

Checked for F1:
- The remaining readers of a Weaver batch record's `Status` are `internal/battencli/overview.go:156` and `:180`, `internal/runplan/progress.go:75`, and the verify summary at `internal/weaverengine/verify.go:375`. The verify summary lists batches that have ended done, so it never sees `waiting`. The two overview sites are the intended consumers.
- `run.go:449` runs before each new attempt is appended. A re-entry after a needs-parent stop therefore clears `waiting`, and `MarkTerminal` overwrites the status when the batch records done.
- Both the set in `record.go` and the clear in `run.go` sit on the same `Record` pointer, and `runBatch` reads it from `st.Batches[number]`.
- I found no case where the proposal breaks another reader. I did not trace any reader of a `waiting` status outside the paths above.

F2 and F3 only add help and doc text, and their wording matches the draw code the review cites.

Tool calls: 2.
- `grep` for `.Status` readers across `runplan`, `weaverengine` and `battencli`, because my context lacked the readers.
- `Read` of `internal/weaverengine/verify.go:360-380`, to see whether the verify summary prints a waiting batch.

No throwaway repository was created.
