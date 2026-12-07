```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change (`71f8a739d`, amend deny pattern).

no findings

The doc comment in `amend.go`, the new deny rows, the regenerated golden, the `amend` row's list of passes in `rows.go` and the amend bullet in `_lym/landing/summary.md` agree with each other.

Outside scope: the publish deny's `git … push` alternative (`internal/shellguard/rows.go:620`) still reads `-C`'s value with `scope.word()` and has no `-c` or `--git-dir <value>` form, so `git -C "/x" push` likely passes. I did not run it. The fix neither touched nor worsened it, so it is not a finding against this change.

Tool calls:
1. Searched the repository for other text describing the amend deny and for sibling git-flag patterns; my context held neither.
2. Read the diff stat and the `publish` and `amend` sections of `rows.go`; my context did not hold those spans.

No throwaway repository created.
