```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or fixes, find the test that pins it, and flag any narrow tests the diff adds.

Per critical behaviour, the test that pins it:
- The diff adds or fixes no behaviour. It only adds comment lines to the doc comment of `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` (`internal/gatecli/farmdotnetumask_integration_linux_test.go:18-23`). No test is needed, and comment prose is exempt from test economy.
- The comment says the fault stays covered below the farm. These existing tests hold it, and the diff leaves them unchanged:
  - Toolchain store under umask 077, for a new version and a kept version with closed modes: tier0 `TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask` (`internal/farmserve/toolchainmode_linux_test.go:23`).
  - Install directory set to 0700, binary and kept distribution opened to 0755: tier1 `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary` (`internal/farmserve/rootprep_linux_test.go:71`).
- No test assertion changed. The test body (lines 26-37) is untouched, so no check was loosened.

Narrow tests the diff adds: none.

Findings: none.

Tool calls: none made. The context already held the diff, both cited tests and the test body.
Throwaway repositories created: none.
