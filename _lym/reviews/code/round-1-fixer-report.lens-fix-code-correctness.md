```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checking the correctness of the code this fix changed. The only code change is the new finding kind in `internal/pattern/check_test.go`.

**LOW: the file header of `internal/pattern/check_test.go` is now false.**
- **Changed text:** the new `KindUnreadableBackground` constant and its use in the `fs.ReadFile` error branch of `checkBackgrounds`.
- **Problem:** the header says the file covers `Check` with "one case per finding kind plus the clean overviews". `KindUnreadableBackground` has no row in `TestCheck`.
- **Evidence:** `check_test.go:1-2`. Every other kind in the const block has a row in the `TestCheck` table. Before the fix, the unreadable branch reported `oversize-background`, which had a row.
- **Note:** F9 says to add no test, so rewording the header closes this.

The branch itself is correct. For a dangling symlink under `pattern/`, `fs.ReadDir` lists it as a non-directory and `fs.ReadFile` fails. The finding then carries `unreadable-background` with the `cannot read …` message, and `continue` skips the size check. The fixer's earlier search of `.go` and `.md` files showed the kind constants used only in this file, so no caller is left broken. The fix added no test.

No further tool calls, and no throwaway repositories created.
