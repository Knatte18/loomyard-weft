```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that would catch it breaking.

**Critical behaviour → test that pins it**
- **The listener sends each distribution the farm lacks, each with its own end frame** (`internal/farmlisten/provision.go`): pinned by `TestProvisionSendsEachToolchainDistributionTheFarmLacks`.
- **The farm sends each toolchain stream to its own spool and keeps each one under its own language and version** (`internal/farmserve/connection.go` `control` and `beginProvision`, `provision.go` `machine.provision` loop): **none**.
  - `TestBeginProvisionRefusesWhatItCannotMeet` drives only single-toolchain refusals.
  - `TestStoreToolchainKeepsADistributionOnlyWithItsProgram` stores one stream directly.
- **The farm looks up a dependency that names its language in that language's cache** (`internal/farmserve/language.go`): pinned by the two new rows of `TestMissingDependencies`.
- **The caller writes the dependency streams in the order the farm reads them, own language first and then each extra, each into its language's cache** (`internal/gatecli/farmattempt.go` `sendTree`, `internal/farmserve/runsession.go` `layOutTree`): **none**.
  - `TestRunSession` (`runsession_integration_linux_test.go:77`) runs a Go request with no `ExtraDependencies`.
  - The farmattempt integration test's `hookedTree` (`farmattempt_integration_linux_test.go:318`) is Go-only, so no extra group is ever sent.
- **The caller splits missing dependencies into its own language and one group per extra language** (`internal/gatecli/farmattempt.go`): pinned by `TestSplitMissingDependencies`.
- **The run environment of an extra toolchain** (`internal/farmserve/runner.go`: its directory on PATH after the hub's, its language's settings merged in, a refusal when the farm lacks it): **none**. No runner test names `ExtraToolchains`.
- **An extra language's system libraries are installed** (`internal/farmserve/provision.go` `provisionPackages`): pinned by the new row of `TestProvisionPackages`.
- **The `farm.toolchains` config key loads**: pinned by the new row of `TestLoadConfig`.

**Findings**

1. **MEDIUM, design. Nothing tests the farm routing several distribution streams.**
   - Location: `internal/farmserve/connection.go` (`control`, `beginProvision`) and `internal/farmserve/provision.go` (`machine.provision` loop).
   - If the routing broke, for example an end frame that does not advance the spool list, or streams stored against the wrong entry, a .NET distribution would be kept under the Go toolchain directory or not at all. That corrupts the farm's toolchain store, and the farm would run the wrong toolchain.
   - Evidence: `connection_test.go:143-200` sends at most one stream; `grep` finds no test naming `SendsExtraToolchains` on the farm side.
   - Fix: add a case to `TestBeginProvisionRefusesWhatItCannotMeet`'s package, using `callerPair` and `connectionOn`. It sends a Provision with `SendsToolchain` and one `SendsExtraToolchains`, then two data-and-end streams, and asserts both versions are kept in their languages' toolchain directories with no staging left.

2. **MEDIUM, design. Nothing tests that the stream order the caller writes matches what the farm reads.**
   - Location: `internal/gatecli/farmattempt.go` (`sendTree` writing `dependencies` then `extraArchives`) and `internal/farmserve/runsession.go` (`layOutTree` streams loop).
   - If the order or the lengths drifted, NuGet files would go into the shared Go module cache, or the tree would be read from the wrong offset. That corrupts a cache every later run shares, or the run's tree.
   - Evidence: `runsession_integration_linux_test.go:77` is a Go request with no extra streams; `farmattempt_integration_linux_test.go:318` is a Go-only `worktreeTree`; `grep` finds no test naming `ExtraDependencies`.
   - Fix: add a row to `TestRunSession` whose request carries a nonzero `DependencyBytes` and one dotnet `ExtraDependencies` stream, including the case where the own-language stream is empty. Assert that each stream's files land in their own language's cache and that the tree lays out whole.

3. **LOW, design. Nothing tests the extra toolchain's run environment.**
   - Location: `internal/farmserve/runner.go:110-156`.
   - If the extra toolchain's directory dropped off PATH, or its `DOTNET_ROOT` and `NUGET_PACKAGES` settings were lost, the .NET tests would skip on the farm again with nothing failing. That is the defect this task exists to remove.
   - It is graded LOW because it neither loses data nor corrupts a record.
   - Evidence: `grep` finds no runner test naming `ExtraToolchains`. `TestRunnerMode` and `TestRunnerNamespacesAndMounts` drive the hub language alone.

None of the narrow tests the diff adds is redundant: each covers a behaviour no other test holds.

Tool calls:
1. `grep` across tests for the new fields, spool and distribution frames, and `DependencyBytes` users, to find which tests touch the new behaviours. The manifest held no test files.
2. `grep` for the toolchain-store, runner-env, dependency and runFarmAttempt test files, to place the candidate tests.
3. `grep` of `farmattempt_integration_linux_test.go`, `connection_test.go` and `connection_integration_linux_test.go`, to see whether the fake tree and the connection tests cover extra languages.
4. `sed` of `connection_test.go:143-200`, plus `grep` of `runsession_integration_linux_test.go` and the toolchain-store tests, to confirm their scope is a single toolchain and Go only.

No throwaway repositories were created.
