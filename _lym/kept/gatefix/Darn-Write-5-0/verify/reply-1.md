All three listed failures are fixed in commit `a49d8ab41`; none are left.

- `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/SeededRefuseRawReachesSettingsAndNotice`
- `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/ScopelessGateKeyStillLaunchesWithRefuseRaw`
- `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch/AbsentGateConfigRendersNoRefuseRawRow`

The new LLM-credit shell guard row adds one Bash deny, and these cases still pinned the old counts.
The expected counts in `settings_test.go` went from 14, 14, 12 to 15, 15, 13.

`lym gate test --gate darn-write` passed afterwards. It does not lint comments; this fix touches none.
