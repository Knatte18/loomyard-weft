The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/paused-run-commits-unpushed/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/SeededRefuseRawReachesSettingsAndNotice:
internal/shuttleengine/claudeengine/settings_test.go:1077: settings.json carries 12 Bash denies; want 11

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/ScopelessGateKeyStillLaunchesWithRefuseRaw:
internal/shuttleengine/claudeengine/settings_test.go:1077: settings.json carries 12 Bash denies; want 11

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/AbsentGateConfigRendersNoRefuseRawRow:
internal/shuttleengine/claudeengine/settings_test.go:1077: settings.json carries 11 Bash denies; want 10

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
