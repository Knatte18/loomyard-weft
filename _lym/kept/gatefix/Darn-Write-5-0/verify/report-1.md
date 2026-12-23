The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/no-llm-line-in-commits/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/SeededRefuseRawReachesSettingsAndNotice:
internal/shuttleengine/claudeengine/settings_test.go:1177: settings.json carries 15 Bash denies; want 14

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/ScopelessGateKeyStillLaunchesWithRefuseRaw:
internal/shuttleengine/claudeengine/settings_test.go:1177: settings.json carries 15 Bash denies; want 14

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/AbsentGateConfigRendersNoRefuseRawRow:
internal/shuttleengine/claudeengine/settings_test.go:1177: settings.json carries 13 Bash denies; want 12

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
