Fixed every failure in the report, in commit `314190989` (comment text only):

- `internal/battencli/leftoverpairs.go`: the wrapped comment on `claudeAgentWorktreesDir` is now one sentence per line, and the over-long line on `madeForClaudeSubagent` is shortened.
- `internal/shuttleengine/claudeengine/hookcmd_integration_test.go`: the over-long doc line is split into two sentences.
- `internal/shuttleengine/claudeengine/settings.go`: the wrapped comment on `steerAgentWorktreeDeny` is now whole sentences.
- `internal/shuttleengine/claudeengine/settings_test.go`: the over-long doc line is shortened.

Nothing left unfixed.
`lym gate test --gate darn-write` ran after the commit: tier1 3598 passed and the tier0 guards 168 passed, with 0 failed.
