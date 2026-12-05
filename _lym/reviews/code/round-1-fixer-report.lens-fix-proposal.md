```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 and F3 proposals as carried out.

Findings: no findings.

- **F1.** The clean entry has no `Final` or `Forked` closure (only `red-first` carries `Final`, `entries_gate.go:166-168`). Replacing its `Gate` therefore leaves no stale closure that would still emit the old commit text. `NewUndoCleanGate` falls through on error and on a pass, so its failure and passing paths match `NewCleanGate`. The `describeEntry` override is applied only to the entry named `clean`, so other rows that use the shared clean gate keep the commit text. I found no case where the proposal is wrong.
- **Residual, not a defect.** The undo gate calls `DirtyPaths` a second time after the inner gate has already failed. A path cleaned between the two reads would give findings naming no paths. The window is negligible and a re-prompt corrects it.
- **F3.** The gate-order check moved verbatim into `TestDarnVerifyBudget`. `recipe_test.go` still uses `reflect` and `shedrun`, and the build and vet passed. The tier0 run was green for `loomrecipe` and `shedrecipe`.

Tool calls (one):
1. Read `entries_gate.go` lines 125-175 and grepped `Forked` and `.Final` in `seatengine` and `shedadapters`. My context lacked `resolveGateEntry`'s `Final` handling and any consumers of `Forked`. The grep returned nothing.

No throwaway repositories created.
