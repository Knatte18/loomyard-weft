```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F2 and F3 fixes (fix-code-consistency lens).

Sets left unchecked: none. F1 is the parent's call and the fixer did not touch it.

- **F2:** The branch diff shows that only `tip` and `commitFileAt` moved from `syncGit rev-parse` to `refAt`, and both now fail on an empty result. The other `refAt` callers are not replacements made by this change, and several of them expect `""`. `syncIsAncestor` still returns false on an error, as it did before.
- **F3:** The before columns, the after figures and the `Landlock` count agree with their sources: exactly three tests call `installTenterInFreshHome`.

Findings:

1. **LOW**, `_lym/landing/summary.md`, the `## Figures` table (`internal/fabriccli` after = 3,016).
   - The table's new 3,016 disagrees with the census directly below it, whose `internal/fabriccli` column sums to 3,012 (1,118 + 916 + 88 + 890).
   - The `internal/fabricengine` column sums to 5,831 and matches its row, so a reader would expect `internal/fabriccli` to match too.
   - The census sentence, "A census run of each package with `-parallel 1`", does not say that its total differs from the table's.
   - Fix: state that the census is a separate run whose `internal/fabriccli` total is 3,012.

Throwaway repositories created: none.

Tool calls:
- `grep` of `refAt(` callers plus the branch diff of the test files: my context did not show the other callers or which sites the branch had replaced.
- `git diff` of `broadsync_test.go`: my context did not show that hunk.
- `grep` for `Landlock` and `installTenterInFreshHome`: my context did not show which tests need Landlock.
