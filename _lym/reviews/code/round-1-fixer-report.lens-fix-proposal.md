```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fixer carried out as proposed (F1, F2, F3, F5, F6, F7, F8).

no findings

I could not build a case where any of these proposals is wrong or breaks something elsewhere:
- F2: `readTreeAnchor` and `readMarker` in `internal/fabricengine/reconcile.go` can produce the states the two new rows use.
- F7: dropping the phase after a failed read matches `runRule` in `internal/fabricengine/executor.go`.
- F8: my search of `*_test.go` under `internal`, `cmd` and `tools` found no test that asserts the unwire report's `weft_content` or `git_exclude` value or drives `FilterHubReserved`. The only hit on the reserved names is a check of the `HubReservedNames()` list itself.

I created no throwaway repository.

Tool calls:
1. Read `reconcile.go` (engine), the `ShortnameErr` writers, `FilterHubReserved` and `HubReservedNames`; my context lacked the engine's writers and the name set.
2. Searched the test files for the unwire fields and the reserved-name filter; my context lacked that search.
