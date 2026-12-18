```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 and F3 fix commits.

Findings whose set I left unchecked: none.

no findings

- **F3:** the earlier repo grep shows no other hand-built `refs/heads/` join in non-test `internal/loomcli` code after the fix. The remaining literals there are in tests.
- **F1:** the restored `tools/h.go` commit and assertion agree with the later `DarnTreeScopeFollowsTheTaskDiff` step. It commits `tools/a.go` on the same copy, its diff stays wholly under `tools/`, and the whole-package tier 1 run passed.
- **Change description:** nothing in `_lym/landing/summary.md` matched by the search contradicts either change.

Tool calls:
- I grepped `_lym/landing/summary.md` for tree-scope, ref-name and file claims, because my context did not hold that file.
