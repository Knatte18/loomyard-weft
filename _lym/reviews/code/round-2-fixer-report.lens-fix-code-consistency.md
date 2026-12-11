```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

- **Symbol set** (`DiffCall`, `PassesOnTree`, `overDiff`, `treePasses`, `passedByAnotherCall`): a grep of `internal`, `cmd`, `pattern`, `docs`, `contracts` and `_lym/landing` finds no remaining use. The only hit is the unrelated `DirtyDrivingWorktreePassesThrough` name in `internal/battenshed/create_test.go:221`.
- **Doc phrases**: no leftover "another verify passed", "narrows with --diff", "Neither narrowing" or "Neither flag". The three "brought no parent commits" hits in `finalize_preverify.go:190,196` and `finalize.go:1156` describe the pre-verify skip. `finalize_preverify.go:194` still reads `mergedUpToDate`, which the fix kept.
- **Gap I did not search**: `gatecli/doc.go` lines 262 and 265 still describe a `--diff` call. That flag stays as a CLI form, so those lines are not stale.

One call made: a `grep` over the repository for the removed symbols and the stale phrases, because my context held only the changed files, not the rest of the tree.

No throwaway repositories created.
