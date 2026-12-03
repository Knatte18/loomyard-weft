```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning the search behind each set-premised finding and checking that the fix covers every member.

**Unchecked findings:** none. F1 and F2 have set premises; F3 and F4 each concern a single site.

**Result: no findings.**

- **F1:** `hubAccountLetters` is read in `reconcileWorktree`, `carryMovedRunSettings` (run only when `!hubWideSkipped`) and `addRenamedAccountLetters` (inside the hub-wide write). All `reconcileWorktree` and `RenameWorktreeValues` call sites pass the new argument. The rename-timing claims in `hubreconcile/doc.go`, `PATTERN-config-layers`, the `dobbyengine` package doc and the change description state the new hold. The searched templates make no claim about when a rename happens.
- **F2:** the one account-only entry with `run_settings` is now asserted, and both `boardAccounts` call sites take the new two-value return.
- **F3, F4:** each single site is changed as the review asked.

Tool calls (2 of 6):
- A grep over `internal`, `pattern`, `docs` and `cmd` for rename-hold wording, `hubAccountLetters` and pair calls, because my context held no repo-wide search for those claims.
- A grep over the YAML, template and Markdown files under `internal` for account-rename claims, because the templates were not in my context.

I created no throwaway repositories.
