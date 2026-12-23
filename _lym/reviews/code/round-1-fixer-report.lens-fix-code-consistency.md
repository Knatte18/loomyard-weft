```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that this session's change set agrees with its surroundings.

**Findings whose set I left unchecked:** F1, F3, F6 and F9. Their premises are single sites, and this session's edits to them were none beyond folding F1's test. I checked F4's set, the bounded waits.

**no findings**

- **Test fold:** the renamed subtest has no other reference under `internal`, `pattern` or `docs`.
- **Summary line 13:** the two callers it dropped do not appear among the `HolderNote` callers in the merged tree.
- **F4 set:** the friction and land locks still pass `Holder`. The `TryAcquireWriteLock` sites I read in `reflect.go` and `farmssh.go` do not wait, and `HoldRecordsWriteLock`, which the summary names, still exists.

Tool calls (no throwaway repositories created):
1. One grep for the old and new subtest names, `HoldRecordsWriteLock`, and the friction-lock and `Holder` sites. My context lacked those definitions.
2. One grep reading the try-lock sites in `reflect.go`, `pull.go` and `farmssh.go`. My context showed only the matching lines, not whether they wait.
