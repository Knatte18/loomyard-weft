```yaml
lens: code-tests
outcome: reported
```

Task restated: the code-tests lens. For each critical behaviour the diff adds or fixes, I looked for the test that would fail if it broke, and for narrow tests that one broad test could hold.

**Critical behaviour → pinning test**

1. **The packages list for a .NET caller includes the runtime libraries, each once.** `provisionPackages` builds this list. `TestProvisionPackages` (internal/farmserve/provision_test.go:61) pins it with literal expected values, so it is not tautological.
2. **`machine.provision` installs that list.** The fix is that `machine.provision` now calls `provisionPackages`, which adds the .NET libraries. No test pins this: going back to `request.Packages` at internal/farmserve/provision.go:462–463 would leave every test green.
   - `TestProvisionRefusesAToolStillBelowTheFloorAfterTheInstall` (apt_integration_linux_test.go:217) only sends a language-less `Provision{Packages: {"jq"}}`.
   - `TestProvisionInstallsAMissingPackageBeforeAnyGrant` does the same.
3. **The next Hello reports on the provisioned list.** The connection now hands `provisionPackages` to `rememberPackages` (connection.go:208). No test drives a .NET Provision. serve_test.go:471 covers only named packages. This is less critical, because the Hello only tells the caller what is installed.
4. **A silent farm run lists its log's last error line.** `TestTierFailedRun_AFarmRunThatReadNoTestListsItsLogsLastErrorLine` (failurereport_test.go:333) pins it, with negative rows for:
   - a local run
   - a run that read a test
   - a run with a cause
   - a log with no error line

   The expected values are literals. The rendering under `its output:` is the existing `reportLines` path, which this diff does not change.

**Findings**

- **MEDIUM, design.** Location: internal/farmserve/provision.go:462. Nothing tests that `machine.provision` installs a .NET caller's runtime libraries. `TestProvisionPackages` tests the helper alone, so the fixed bug (`libunwind` missing on the farm) could come back unnoticed if the wiring changed. Fix: add a row to `TestProvisionRefusesAToolStillBelowTheFloorAfterTheInstall`, or to a provision flow test that already uses `aptStandIn`, with `Toolchain{Language: farmwire.LanguageDotnet}`. It should assert the apt-get install run names `libunwind8` and `libicu-dev`. Evidence: provision.go:462–463; apt_integration_linux_test.go:217 and 255 send only language-less Provisions.
- **LOW, design.** Location: internal/gatecli/failurereport_test.go:333. The diff adds a second top-level test of `tierFailedRun` beside `TestTierFailedRun_NamesTheModuleOfItsRunDirectory` (failurereport_test.go:305). Both are narrow tests of the same function, and one table-driven `TestTierFailedRun` could hold them as rows comparing the whole `failedRun`. Fix: merge the new rows and the existing module case into one `TestTierFailedRun`. Evidence: failurereport_test.go:305–331 and 333–365.

**Tool calls**
- Grepped the farmserve test names and provision call sites, and the existing `TestTierFailedRun_*` tests, to find which tests exercise `machine.provision` and `tierFailedRun`. The reading list for this review named no test files.
- Read apt_integration_linux_test.go:185–286 and grepped the Hello-packages tests, to see which `Provision` requests the provision flow tests send. My context did not hold those tests.

No throwaway repository was created.
