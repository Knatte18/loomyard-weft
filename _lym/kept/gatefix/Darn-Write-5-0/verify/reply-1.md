Both failures had one cause and are fixed in commit `56ef50857`; none are left.

- `TestTierPurity_UntaggedTestsSpawnNothing` and `TestTierTags_OneTierPerTestFile`: `internal/tenting/agentpolicy_test.go` mixed tier0 and tier1 tests.
  The tier0 test `TestAgentPolicy_GrantsNoPathToTheCredentialDirectory` moved unchanged to `internal/tenting/agentpolicy_credential_test.go`.
  The tier1 test and its `go list` spawn stay, so the allowlist entry for the old file in `cmd/lym/hermeticenv_test.go` still holds.

`lym gate test --gate darn-guards`, `lym gate test --gate darn-write` and `lym loom lint-comments` pass on the fix.
