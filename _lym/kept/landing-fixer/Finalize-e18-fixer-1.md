verdict: fixed

## Parent changes

## Fixes

- 6d1a998c6 moves `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` (tier2) out of `internal/gatecli/farmdotnet_integration_linux_test.go` into its own file, `internal/gatecli/farmdotnetumask_integration_linux_test.go`, so the old file holds only its tier1 test and `TestTierTags_OneTierPerTestFile` passes; the test's body, doc comment and upkeep marker are unchanged, and the moved test still compiles and runs at tier2 (it skips here because dotnet is not on PATH, as before the move).
