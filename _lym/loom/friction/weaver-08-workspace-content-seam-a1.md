Card 8 workspace-content seam: the test-only-code guard failed only at the batch gate.

The card gate passed, but `InstallWorkspaceContent` has no production caller until card 9 installs the ide hook from `main`.
The batch gate's `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` flagged it, and the fix was an allowlist entry in `cmd/lym/testonlycode_linux_test.go` as a follow-up commit.
That entry must go when `main` installs the hook, so card 9 removes it.
