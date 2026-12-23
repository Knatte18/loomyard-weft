```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checking that the fix change set agrees with its surroundings and covers each finding's whole set.

Findings whose set I left unchecked: none.

no findings

What I checked:
- **F1:** among the `fabric-batten.md` rows for `fabriccli`, the stand-ins this diff removed are the removal-result literals and the marshalled hibernate request. Both new clauses name them.
- **F2:** `test-cut-fault-study` is referred to only by its own report and its `README.md` entry, and both are updated.
- **F4 and F5:** each path the finding names has a row, and the change description names both.
- **F6:** no `_test.go` file under `internal` or `cmd` holds the worktree-context, `clone` usage or `merge` usage texts I searched for, so the rewritten cell holds.

Tool calls:
1. Grep of `docs/research/no-fake-other-modules/*.md` for the `fabriccli` test files, since my context held only a two-line grep of it.
2. Grep for references to the fault study, since my context held only its report and index entry.
3. Grep of the test files for the refusal texts, since my context held no search for kept cover.
4. Read of `fabric-batten.md` lines 25-38, since the grep did not show the whole `fabriccli` table.
