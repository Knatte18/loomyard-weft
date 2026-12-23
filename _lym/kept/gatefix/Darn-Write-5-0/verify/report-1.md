The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/run-agents-push-through-lym/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/SeededRefuseRawReachesSettingsAndNotice:
internal/shuttleengine/claudeengine/settings_test.go:1154: settings.json carries 16 Bash denies; want 15

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/ScopelessGateKeyStillLaunchesWithRefuseRaw:
internal/shuttleengine/claudeengine/settings_test.go:1154: settings.json carries 16 Bash denies; want 15

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/AbsentGateConfigRendersNoRefuseRawRow:
internal/shuttleengine/claudeengine/settings_test.go:1154: settings.json carries 14 Bash denies; want 13

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
