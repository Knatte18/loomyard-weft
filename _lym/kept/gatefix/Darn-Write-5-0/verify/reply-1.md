Fixed all listed failures in `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch`
(`SeededRefuseRawReachesSettingsAndNotice`, `ScopelessGateKeyStillLaunchesWithRefuseRaw`, `AbsentGateConfigRendersNoRefuseRawRow`).

Cause: f923ba47d added the `amend` deny row and left these exact Bash deny counts unchanged.
Each expected count is raised by one; the assertions stay exact, and no product code changed.

`lym gate test --gate darn-write` passed after the commit. Nothing is left unfixed.
