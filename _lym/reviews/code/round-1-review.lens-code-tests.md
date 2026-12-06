```yaml
lens: code-tests
outcome: reported
```

I reviewed the diff's tests under the code-tests lens. No critical behaviour lacks a test. There are three LOW findings: two about narrow tests and one about test isolation.

**Critical behaviours and the tests that pin them:**
- **Wheel checked against the lock's SHA-256 before it is held, with no partial or refused file left:** `TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks` (`internal/farmlisten/uvlock_test.go`). It asserts the error, then walks the wheel root for `bad-*` and `.part*` files.
- **Edges followed only when their marker holds, so no package an install needs is missed:** `TestReachedWheels` (the 3.12 and 3.10 rows over the recorded lock) and `TestEvalMarker` (`uvlock_test.go`).
- **Wheel tag filter (py3 with any, an older cp with abi3, no wheel for the machine):** `TestReachedWheels`.
- **Marker path cannot escape the wheel root:** `TestHeldFiles` rows PythonAVersionWithASlash and PythonANameWithASlash. Also `TestIsDependencyFile` rows for an unnormalized name, an sdist and a wheel in a subdirectory (`internal/farmwire/dependency_test.go`).
- **Farm keeps a package held only through its marker:** `TestMissingDependencies` rows APythonPackageWithItsMarkerIsHeld and APythonPackageWithItsWheelsAndNoMarkerIsMissing (`internal/farmserve/language_test.go`).
- **Trim removes the marker together with its wheels, as one item:** `TestTrimRemovesEveryKindOfItem` and `TestCacheItemsOfEachLanguage` (`internal/farmserve/trim_test.go`).
- **Farm installs markers after the other files:** existing generic code in `receiveDependencies`, not changed by this diff, so outside the set.
- **System interpreter refused as a toolchain:** `TestUVInstallOf` (`internal/farmlisten/provision_test.go`).
- **uv travels into the install's `bin`:** `TestWriteToolchainRoot_APythonInstallCarriesTheUVOnPath`.
- **Toolchain that is neither provisioned nor held stays local:** `TestToolchainCause` (`internal/farmlisten/state_test.go`).
- **Listener drains when the anchor toolchain changes:** `TestListenerDrainCause` (`internal/gatecli/farm_test.go`).
- **farmBar keeps a python tier local when there is no `uv.lock`:** `TestFarmBar` row "a python hub whose worktree holds no uv.lock stays local".
- **Run settings (`UV_OFFLINE`, `UV_PYTHON`, `UV_FIND_LINKS`, `UV_CACHE_DIR`):** `TestRunSettings` python row (`internal/farmserve/language_test.go`).
- **Lock version other than 1, and a reached git or URL source:** no test, as the summary says. A break there fails the farm's install as a failed tier; it does not land wrong code or corrupt a record, so it is a single-refusal gap and no finding.
- **`Held` written on Hello and cleared on drop (`accept.go`), and the listener admitting a held toolchain (`socket.go`):** no test. A break gives a failed or fallen-back farm attempt, not corrupted state, so no finding.

**Findings:**

1. **LOW, consistency** — `internal/farmlisten/dependencies_test.go:147`
   `TestWorktreeDependencies_APythonHubWithNoUVLockIsRefused` is a narrow test that `TestWorktreeDependencies` could hold. Adding a toolchain-version field to that table makes this case one row.
   Evidence: the table loop builds a fixed no-version `toolchain` reader at `dependencies_test.go:136-138`; the separate test exists only to pass the version `3.12.7+uv0.13.9`.

2. **LOW, consistency** — `internal/gatecli/farm_test.go:149`
   The subtest `AnAnchorToolchainTheListenerDidNotReadAtStart` sits outside the `TestListenerDrainCause` table. It would be one row if the table gained a `provisioned` field next to `anchor`.
   Evidence: the loop passes a fixed `provisioned` at `farm_test.go:143`; the extra subtest only changes that argument, at `farm_test.go:151`.

3. **LOW, consistency** — `internal/gatecli/farmroute_test.go:357`
   The `TestFarmBar` python row depends on the test process's working directory. Its `testRequest` sets no root, so `dependencyCause` reads `uv.lock` relative to `internal/gatecli`, and the pinned text includes "open uv.lock: no such file or directory". The row passes only while that package directory has no `uv.lock`.
   Fix: give the request a `t.TempDir()` root and assert the cause from that path.
   Evidence: the `execution` built at `farmroute_test.go:112` sets no root; the message is pinned at `farmroute_test.go:357-358`.

**Tool calls:**
- One grep of the farmlisten and gatecli tests for `Held` and `Provisioned`, and of farmserve's `dependencies_test.go` for markers: my context had not shown whether the record's new fields or the farm's marker ordering had tests.

I created no throwaway repository.
