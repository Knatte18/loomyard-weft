```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (`renameRecased`, the duplicate-shortname skip in `Add`, the subtest rename).

No findings.

- **`renameRecased`, one case variant:** `quarry.cmd` is renamed to `Quarry.cmd`, then written, and `removeRenamed` keeps it because the paths match under `EqualFold`.
- **`renameRecased`, both spellings standing on a case-sensitive disk:** the rename replaces the other file, and the write then puts the current content there.
- **`renameRecased`, failed rename:** `Add` returns the wrapped error before it writes anything.
- **Duplicate-shortname skip:** the first hub listed names the launcher. `removeRenamed` or the rename takes away the other file.
- **Callers:** `Add`'s signature is unchanged, and the callers I saw in the search still hold.
- **Tests:** the fix added none. The subtest rename changes only its name.

One limit for the fixer-report, not a finding: nothing shows that `os.Rename` changes the spelling on a case-insensitive filesystem reached from WSL. If that filesystem treats both names as the same file, the rename could succeed without doing anything, leaving the old name as before the fix. The review already marks this as unverified, and I did not verify it either.

Tool calls: none.
