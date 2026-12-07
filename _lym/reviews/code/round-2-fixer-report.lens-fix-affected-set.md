```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 fix, covering every global-flag value form that can hide `commit --amend`.

Unchecked findings: none (F1 is the only one).

**LOW**: `internal/shellguard/amend.go`, the `flag` alternation `--(git-dir|work-tree|namespace)` and the doc comment above it.
- **Summary:** the set of git global flags taking a set-apart value is incomplete, since `--config-env` and `--attr-source` are missing.
- **Evidence:** with git here, `V=x git --config-env user.name=V config user.name` printed `x`, and `git --attr-source HEAD rev-parse --is-inside-work-tree` printed `true`, so both take the next word as their value.
- **Effect:** `git --config-env user.name=V commit --amend` and `git --attr-source HEAD commit --amend` still pass. The `-` + word alternative takes only the flag, and the value word then ends the flag loop before `commit`. I derived this from the pattern and did not run it through the row.
- **Change:** add both names to the alternation and to the doc comment.

Outside this change set, not a finding: the publish row's git push pattern (`internal/shellguard/rows.go:620`) still matches `-C` values with `scope.word()` and has no `-c` alternative. By the pattern, `git -C "/x" push` and `git -c k=v push` pass it.

Throwaway repositories created: none.

Tool calls:
- One Bash call: ran the two read-only git commands and grepped `internal/shellguard` for git patterns. My context did not show how git parses those flags or whether another pattern shares the flag loop.
