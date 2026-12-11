```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1/F2 change set.

Findings whose set was left unchecked: none.

no findings

The searched Go, markdown and YAML text outside `_lym` agrees with both drops restoring the earlier reading. That covers the `postWatchLines` doc, the `doc.go` run-watch bullet and the renamed test row. `docs/research/bug-hunt-sessions.md:56` records the originally filed fault, so it needs no change.

Tool calls:
1. `grep` over `*.go`, `*.md` and `*.yaml` (excluding `_lym`) for dropped-watch-line wording, the age constant and the old row name, because my context only held matches from `internal/dobbyengine` and partial `internal`/`docs` hits.
