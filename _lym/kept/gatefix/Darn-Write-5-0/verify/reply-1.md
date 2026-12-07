Fixed `internal/lymcwd.TestEnforcement_FabricVocabulary/tree-scan`:
`internal/loomcli/armwithin_integration_test.go` imported `internal/weftname` outside its owner set.
The test now takes the code checkout and records sibling from a `hubforge` pair fixture; its assertions are unchanged.
The guard's allowlist is unchanged.

Committed as a `fix:` commit.
`lym gate test --gate darn-write` exited 0 with no failures.
No listed failure is left.
