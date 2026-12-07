verdict: fixed

## Parent changes

## Fixes

- 86d6efd01 — fixes `TestTierTags_OneTierPerTestFile`: `internal/autonomyengine/module_test.go` held tier-0 and tier-1 test functions; the tier-1 test `TestModule_MailsTheOrchNothingForAReleasedDraftOrAnAgentWaitingOnItsAnswer` moves unchanged to `internal/autonomyengine/module_quiet_test.go`, and `module_test.go` drops its header clause and the import only that test used. The guard passes at tier 2, and the autonomyengine tests pass at tier 1, the moved test included.
