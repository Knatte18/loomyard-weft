```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1, F4 and F2 fixes cover every member of their sets.

**Unchecked:** F3. Its set is the tracked board paths, and `assertConfigDirClean`'s remaining callers were not searched.

No findings.

- **F1:** `Actions` has no caller outside `internal/stopclass/stopclass_test.go`, and the only declaration is now `internal/stopclass/export_test.go:11`. No production file, doc or Markdown file names it.
- **F4:** a grep of the whole tree for `autonomyOnCondition` returns nothing, so every use is renamed.
- **F2:** the writers of the triage `Seen` and `DueListed` sets are `advanceTriage` (the delete, the first-triage reset) and the post-line update, all in `internal/dobbyengine/triage.go`. The `Seen` in `internal/dobbyengine/orphan.go` is the orphan-sight map, a separate type. No other writer depends on the sets surviving the first tick.

Tool calls:
1. One `grep` call covering F1 (`Actions()` callers), F4 (`autonomyOnCondition` uses) and F2 (`Seen` and `DueListed` writers). My context lacked a search for any of them outside the files already read.

No throwaway repositories created.
