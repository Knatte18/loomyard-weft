```yaml
lens: code-tests
outcome: reported
```

Task: review the tests in the diff under the code-tests lens.

**Critical behaviours and the tests that pin them**

| Behaviour (critical because) | Test that would fail if it broke |
|---|---|
| Random token in the tied-child marker, so a farm commands process is never swept as its own child. It broke before: commit fb465c4fa. | **None.** No test names `newChildMarker`, `childMarkerToken` or `LYM_GATE_CHILD`. |
| The commands process starts without an inherited `LYM_GATE_TEST_PID`. It broke before: commit 9e4cfc30d. | `TestRunnerMode`, through its `PARENT_MARKS=0` assertion (runner_integration_linux_test.go:675-687). |
| An update probe refused with ETXTBSY is started again. It broke before: commit 3931882cd. | `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts`, through its `retries` wait of 100ms (update_integration_linux_test.go:701-743). |
| Farm side: NuGet marker files are installed after every other file of the package. Otherwise a concurrent run takes a partial package for a whole one. | **None.** `ANuGetPackageWithItsMarkerIsInstalledWhole` checks only the final contents (dependencies_test.go:450). |
| Hub side: `packageArchive` puts the marker files last in the stream. | **None.** No test drives `DependencySource` or `packageArchive`. |
| An executable dependency file is installed 0755 past a restrictive umask. It broke before: commit 6418f0d17. | Weak. `AnOwnerExecutableFileIsInstalledExecutableForEveryUser` asserts 0755, but under a 022 umask it passes without the `Chmod` fix. Nothing sets a restrictive umask. |
| A dependency stream cannot write outside the cache: refusal of foreign paths and symlinks. | `TestReceiveDependencies` (symlink, upper-case id and foreign-entry rows) and `TestIsDependencyFile` (parent-step and absolute rows). |
| What a lease grant reports as missing, per language. | `TestMissingDependencies`. |
| Hello keeps its frozen `go_versions` and adds `toolchains`, and the wire field names hold. | `TestRun/AHelloListsTheKeptToolchains…` and `TestDecodePairing` (pairing_test.go:170-190). |
| A toolchain distribution is kept only with its program. | `TestStoreToolchainKeepsADistributionOnlyWithItsProgram`. |
| A run finds its toolchain, and is refused one the farm lacks. | `TestFindToolchain`. |
| A .NET distribution is sent with only its own SDK. | `TestWriteToolchainRoot/ADotnetDistributionKeepsOnlyItsOwnSdk`. |
| Go runs keep their environment and caches. | `TestRunnerMode`, plus `TestRunSettings/GoCachesLieInTheRamRoot`. |
| NuGet trim items. | `TestCacheItemsOfEachLanguage`. |

**Findings**

1. **MEDIUM · design** · `internal/gaterun/child.go:32-39`
   The per-process marker token, a fix for a sweep that killed the commands process, has no test that would catch a regression.
   Evidence: the grep for `newChildMarker`, `childMarkerToken` and `LYM_GATE_CHILD` in `*_test.go` found nothing.

2. **MEDIUM · design** · `internal/farmserve/dependencies.go:225-251` and `internal/farmlisten/dependencies.go:314-337`
   No test pins that the marker files are installed or sent last. That order is what keeps a concurrent run from taking a partial NuGet package as held, which corrupts run state.
   Evidence: dependencies_test.go:450 checks the end state only, and no test references `DependencySource` or `packageArchive`.

3. **LOW · design** · `internal/farmserve/dependencies_test.go:455-458`
   The executable-mode row cannot catch the umask fix it was added for. Under a normal 022 umask, 0o755 survives without the `target.Chmod`.
   Evidence: dependencies.go:310-312, and no umask set in any farmserve test.

4. **MEDIUM · design** · `internal/farmserve/namespace_integration_linux_test.go:49-56`
   A check the test held at the review base is now conditional with no `Loosened-Check:` trailer. The `disk=read-only` assertion is dropped wherever `writableDiskDir` returns "". Commit 62277fbb2 explains the change in prose but carries no trailer.
   Evidence: `git log --format=%(trailers)` over the range shows no `Loosened-Check`.

5. **LOW · design** · `internal/farmlisten/dependencies_test.go:572-598`
   `TestExactVersion` is a per-helper test of unexported `exactVersion`, which `TestWorktreeDependencies` already reaches with exact and open ranges. Fold its rows into that table.
   Evidence: dependencies_test.go:517-521, 581-587.

6. **LOW · design** · `internal/gatecli/farmroute_test.go:59-80`
   `TestFarmLanguage` is a narrow test of a three-line unexported helper. It could be a scoper column on `TestFarmDependencies`, which today runs only the Go path.
   Evidence: farmchoice_test.go:242-262, farmroute.go:107-112.

Tool calls:
- One grep of `internal` test files for marker tests, umask settings and archive tests, plus `git log` trailers over the range. My context lacked the test-file contents and the commit trailers.

No throwaway repositories were created.
