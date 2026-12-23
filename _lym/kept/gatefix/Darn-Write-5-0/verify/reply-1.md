Fixed all three failures of `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch`
(`SeededRefuseRawReachesSettingsAndNotice`, `ScopelessGateKeyStillLaunchesWithRefuseRaw`, `AbsentGateConfigRendersNoRefuseRawRow`).

The push deny row adds one Bash deny, so the expected totals in `internal/shuttleengine/claudeengine/settings_test.go` are now 16, 16 and 14.
Committed as `fix: count the push deny in the launch's Bash deny totals`.

`lym gate test --gate darn-write` passed. None left.
