Fixed `TestGateTest_CheckoutRootMovesTheBuildAndTierDirs` (`internal/gatecli/test_integration_test.go`), committed as a `fix:` commit.
A base checkout now runs the shared build only for a language row that sets `red_first_shared_build`.
The test used the default `go` row, so it now sets `scoper: dotnet`. Its assertion is unchanged.

`lym gate test --gate darn-write` exits 0, and `lym loom lint-comments` passes.
Left: nothing from the report.
Note: that run skipped `TestVitestJUnitContract` because `node` is not on PATH.
