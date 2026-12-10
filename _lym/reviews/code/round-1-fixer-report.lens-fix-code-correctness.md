```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix round changed (lens fix-code-correctness).

no findings

- F2 (`replayer_test.go` NameAndClaims): `Claims` tests exact equality (`replayer.go:28`), so `"sub/"+OrchPromptFileName` returns false and `OrchPromptFileName` returns true. The extended condition holds on the correct code and fails with the claim dropped. The gate run in my context shows `TestReplayer/NameAndClaims` failing at `replayer_test.go:82` once `OrchPromptFileName` was removed from `Claims`.
- F3 (`orchprompt_test.go`): the shortened fourth item, the four-backtick fence holding `# Hub orchestrator`, appears only in the role section. `strings.Index` therefore finds that occurrence alone. The gate run in my context shows the test failing at `orchprompt_test.go:64` with the role placed before the entries. `strings` is still used by `Index` and `Contains`, so dropping the `HasPrefix` check leaves no unused import, and the green gate confirms the package compiles.
- F4 (`verbs.go` comment): the change touches only a comment, and `lint-comments` passed. No caller or signature changed.

No throwaway repository created. No further tool calls made.
