The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/risk-secret-content/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/SeededRefuseRawReachesSettingsAndNotice:
internal/shuttleengine/claudeengine/settings_test.go:1141: settings.json carries 17 Bash denies; want 16

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/ScopelessGateKeyStillLaunchesWithRefuseRaw:
internal/shuttleengine/claudeengine/settings_test.go:1141: settings.json carries 17 Bash denies; want 16

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/AbsentGateConfigRendersNoRefuseRawRow:
internal/shuttleengine/claudeengine/settings_test.go:1141: settings.json carries 15 Bash denies; want 14

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:424: lym fabric git-push: Use token "[--" is not <arg>, [<arg>], <arg>..., [<arg>...], --flag <value> or a {...} span; Use token "<git" is not <arg>, [<arg>], <arg>..., [<arg>...], --flag <value> or a {...} span; Use token "push" is not <arg>, [<arg>], <arg>..., [<arg>......

github.com/Knatte18/loomyard/cmd/lym.TestNoDeniedRecovery_ScannedSurfaceHasNone:
cmd/lym/norecoverydeny_test.go:179: `PATTERN-refusal-way-forward` violated:
contracts/specs/refusal-spec.md:17: offers denied command "lym fabric git-push"; lym performs that step itself, name its verb or a non-denied command

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
