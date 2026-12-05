```yaml
lens: fix-consistency
outcome: reported
```

no findings

The one search covered every Go and markdown file outside the review and scratch directories. It found no remaining mention of `ClearProjectRunStatus`, `raddleEntryTask`, `entryNotTask`, "no longer a task" or "filing-mark". The doc and test twins of each change are updated together. The search also found no `split` mentions in the loomengine config template.

Tool calls:
1. `grep` for the removed symbols and phrases across `.go` and `.md` files, plus `split` in `internal/loomengine/configtemplate.go`. My context did not show repo-wide leftovers. `internal/loomengine/doc.go` does not exist, so that part of the search found nothing.

No throwaway repositories created.
