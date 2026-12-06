```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- F2: `carryMovedRunSettings` has three callers (`walk.go:158` and `carry_test.go:89` and `:154`), and all pass `hooks`. `RewriteEntrySettings` has one caller, so its `afterSave` parameter is used again. `afterRunSettingsCarrySave` is set only in `export_test.go:14`.
- F1: `markMergeRecord` is called at `ensure_integration_test.go:718` and `:1013`, both without using a return value. `markForeignMerge` has one call, at `:719`, also bare.
- F3: `arrangeUnpushedHubWide` is called by both subtests. The `unpushedHubWide` type, `moveUpstream` and the `boardkit` import are all used again.
- Not checked: F5 (the cross-module second walk) and F6 (the `uncommitted` log attribute). Neither premise is a set under one key, so there was no search to rerun.

Calls made (2, no throwaway repositories created):
1. `grep` for `carryMovedRunSettings(`, `RewriteEntrySettings(` and `afterRunSettingsCarrySave` across the Go files. My context had no caller listing, and F2's premise is a set of callers.
2. `grep` for `markMergeRecord`, `markForeignMerge`, `arrangeUnpushedHubWide`, `EnsureFailingRunSettingsCarry` and `unpushedHubWide`. My context had no caller listing for the F1 and F3 helpers.
