```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or fixes, find the test that would fail if it broke.

**Critical behaviours and the tests that pin them**
- **The root-mode farm server installs with the `apt-get` stand-in, so provisioning no longer hits the host's dpkg lock.** This is the fix the diff makes. `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` pins it (`internal/gatecli/farmdotnetrootmode_integration_linux_test.go`). If `-test-apt-get` is dropped from `startRootFarm`, `awaitProvisioned` fails the test with "the farm refused the hub's provisioning" (`internal/gatecli/farmdotnet_integration_linux_test.go:228-229`). That holds on a host that lacks `libicu-dev`, which is the host where the task saw the failure.
- **`farmkit.AptStandIn` answers recorded updates and installs in order and logs each run.** This is moved test support. It guards no data and no run state of its own, but the existing callers still pin it:
  - `TestInstallerWaitsOutAHeldLock` and `TestInstallerStopsWaitingOutALockWhenItsContextEnds` (`internal/farmserve/apt_integration_linux_test.go:82`, `:124`) assert the log lines and the answer order.
  - `TestProvisionInstallsAMissingPackageBeforeAnyGrant` (`:206`) asserts an install run through a real server.
  - `TestALeaseThatWaitsForAFailedProvisionIsRefusedWithItsCause` (`internal/farmserve/connection_integration_linux_test.go:18`) asserts a refusal that a recorded held-update answer drives.
  - A wrong recordings path or a broken script would fail each of these.
- **The stand-in runs for a root-of-user-namespace server even though the program's mode is now `0o700`.** Only the root-mode test above exercises this path, and it pins it: a stand-in the server cannot run makes `installer.run` return a run error, and the lease is refused (`internal/farmserve/provision.go:264-265`, `:494-497`).

**Narrow tests the diff adds**
None. The diff adds no test function. It moves a helper and wires one existing test.

**Findings**
None.

**Tool calls**
None. My inherited context already held the diff, the callers of `AptStandIn` and the provision path.

**Throwaway repositories**
I created none.
