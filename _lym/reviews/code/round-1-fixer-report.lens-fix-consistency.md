```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set's agreement with its surroundings (lens fix-consistency).

No findings.

- The F1 bullet in `pattern/PATTERN-config-layers.md` now matches `internal/hubgeom/listedaccount.go:31-34`. That code reads the task's row number and `held.Letters[0]`, and does no setting lookup.
- The F2 interface comment in `internal/shuttleengine/accountkeeper.go` and the Claude doc in `internal/shuttleengine/claudeengine/accountkeeper.go` now agree with each other. Both match the one-time seed in `internal/shuttleengine/claudeengine/accountregistry.go:84-106`.
- `AccountOverview` in `accountkeeper.go` already words the same seed as "writes nothing but the registry's one-time seed". The two now differ only in phrasing, not in meaning.
- The other "without writing" comments are about the row (`internal/shuttleengine/claudeengine/accountrow.go:250`, `internal/shuttleengine/claudeengine/accountenv.go:154`) or the pick (`internal/shuttleengine/claudeengine/accountpick.go:183`). None calls `lettersNow`, so none needs the same edit.
- F3: the removed `unlettered` row, its `listed` entry, its `want` entry and the doc line are gone together. No stray reference remains in the file as shown.
- Observation only, not a finding: the new `PATTERN-config-layers.md` first line runs past 120 characters. The old line was equally long, and the rubric treats that as untouched surroundings.

Calls made:
1. One `grep` over `internal`, `docs`, `pattern` and `README.md` for twin phrasings ("without writing", "writes no row", "seeded", the old PATTERN wording). My context held the changed files, but not the other doc comments that might repeat the wording.

No throwaway repositories created.
