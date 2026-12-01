```yaml
lens: fix-affected-set
outcome: reported
```

Prime is covered by the walk (Main only skips the pair check). Done.

Fix-affected-set report. I reran each finding's own search and found one stale sibling.

- **F1 (set: sites that flag a renamed value in a worktree's own file, plus their docs and tests):** one finding, below. The other sites are covered.
  - `retiredFlag` is called only from `flagRetiredValues`, so every caller gets the new line.
  - The rewritten tests are the only ones that assert the old `{worktree}` text.
  - The remaining "so beam.yaml stops loading there" matches are the local-file rows and the prime's local-file row. Those stay correct, since `local` is true.
  - The prime is covered: `reconcileWorktree` (`walk.go:346`) skips only the pair check for `Main`, then runs `RenameWorktreeValues`.
- **F2 (set: rows that build a waiting state the prime already sets):** no finding. Only the one row builds that state, and it now has `wantNoLine`.
- **F3 (set: the commit trailer):** unchecked. It is a commit message, with no code set to search.
- **F4 (set: callers of `moveLines`):** no finding. The only callers are `beamdefaults.go:42` and `beamdefaults.go:129`. The early return at line 42 has no waiting setting, as the review said. The caller at line 129 is the one filtered.

### [LOW] `CarryAutonomyFull` doc comment is stale
- **Changed text:** `internal/dobbyengine/reinterpret.go:121-123`, which says "Every unattended that still decides a worktree's value is flagged with the way forward. The prime's local value and a value in a worktree's own file are two such cases."
- **Summary:** A value in a worktree's own file is now flagged as rewritten by that worktree's walk, with no way forward. Only a local-file value, the prime's included, still gets one.
- **Evidence:** the new `retiredFlag` branch `renamed && !local`. `TestCarryAutonomyFull` expects the `file-holder` flag to read "the reconcile walk of the worktree file-holder rewrites it to full and commits the file".

Further tool calls (3):
1. `grep` for the old flag wording, `retiredFlag(` and `flagRetiredValues(`, to find every site the F1 change reaches. My context held only the edited spans, not the whole tree.
2. `grep` for `moveLines(`, `MoveLine(` and `.Reported()`, to find every caller in the F4 set.
3. Read `walk.go:344-409`, to check that the walk rewrites the prime's own file as well.

No throwaway repositories created.
