# Card 12 — contract-test-home

**Rename:**
- `internal/lymrelease/installed_contract_test.go` -> `internal/farmlisten/installed_contract_test.go`

**Intent:** Keep the contract test of the installed-plugins recording in lym, since it drives Claude Code through `internal/testkit/llmkit`, which the module cannot import.

Its new home is `internal/farmlisten`, whose listener installs releases by that record.
The package clause becomes `farmlisten_test`, and nothing else changes.
The file holds one test, `TestTheInstalledPluginsRecordingMatchesClaudeCode`, which stays `tier3` and moves whole.
