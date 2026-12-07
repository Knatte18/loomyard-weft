```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the F1 fix (the `amendCommandPattern` flag-value change, its new test rows and the regenerated golden).

**LOW**: `internal/shellguard/amend.go`, doc comment on `amendCommandPattern`: "each of which may be quoted" claims more than the pattern does.
- Input: `bash -c "git -C \"/x y\" commit --amend"` passes.
- Evidence: in the double-quoted-script scope, `quoted` is only `'[^'"]*'` (`rows.go`, third entry of `shellScopes`), and `argument()` excludes `\` and `"`. A value in escaped double quotes therefore ends the flag loop.
- This is not a regression, since the old `word()` passed it too. Only the comment is inaccurate: inside a double-quoted script, the value may be single-quoted only. The result comes from reading the pattern; I did not run it.

Otherwise nothing:
- The top-level, single-quoted-script and double-quoted-script inputs behave as the new rows state.
- Backtracking still lets `-C` match as a bare flag word, so no earlier deny is lost.
- I found no new false deny.
- The parent's pre-fix tier 1 run showed the six rows added before the code change failing.
- The only other file holding the rendered pattern is the golden, which was regenerated.

Tool calls:
- One `grep -rlF` over `internal` and `cmd` for other rendered copies of the pattern, because my context did not show whether other goldens hold it.

No throwaway repositories created.
