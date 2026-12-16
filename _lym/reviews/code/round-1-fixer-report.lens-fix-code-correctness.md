```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's changed code through the correctness lens. That is `assertBoardCommitUnpushed` in `internal/configcli/configcli_integration_test.go`, plus the doc edits.

No findings.

- **Upstream failure:** if `rev-parse --verify --quiet @{u}` fails, the helper now calls `t.Fatalf`. Control does not reach the merge-base check, and the failure message names `boardDir`. The helper's signature is unchanged, so the two callers (lines 427 and 637) still hold. Both pass `boardDir` from `fabriclayout.BoardDir(h.Location.HubPath)`, which is the hubforge copy's board checkout (line 64).
- **Upstream present:** the `merge-base --is-ancestor` branch is unchanged. Exit 1 passes, as it did before the fix.
- **Defect in place:** with the old inline push, `@{u}` would move onto the commit, `--is-ancestor` would exit 0, and the helper would report an error. With the upstream removed, the helper now fails instead of passing silently.
- **Upstream premise:** `internal/hubforge/template_test.go:151` asserts `@{upstream}` resolves on the copy's board. The fixer's earlier grep showed this, so the early-return premise holds. I did not run the red-check on the Fatalf branch (that would mean breaking the fixture), so it is untested.
- **Doc edits:** the added outcome clause sits before the closing "nothing has yet acted on the other findings." in both files. The YAML `outcome: >-` block stays valid, because the added line is plain text with no `: ` and no leading special character.

Tool calls:
1. I grepped the test file for the helper's callers and the `boardDir` definition. My context did not show lines 64, 427 and 637.

I created no throwaway repositories.
