```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds or fixes, find the test that pins it.

**Critical behaviours and the tests that pin them**

| Critical behaviour | Pinning test |
|---|---|
| A wheel's SHA-256 is checked against the lock before it is held, and a bad wheel leaves no file in the wheel root | `TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks` (`internal/farmlisten/uvlock_test.go:92`) |
| The farm keeps a package's marker after its wheels | The receiver orders by `layout.IsHeldMarker` (`internal/farmserve/dependencies.go:80-89`). The `PythonAMarker` row of `TestIsDependencyFile` (`internal/farmwire/dependency_test.go`) pins the python wiring. |
| A package is held per CPython, so a farm that holds it for cp312 is sent it again for cp313 (fix F1, broke before) | `TestMissingDependencies` row `APythonPackageHeldForAnotherCPythonIsMissing`, and the Python rows of `TestHeldFiles` |
| A wheel that markers of several CPythons list is removed only with the marker used last (fix F1, broke before) | `TestCacheItemsOfPythonMarkersSharingAWheelGiveItToTheMarkerUsedLast` (`internal/farmserve/trim_test.go:487`) |
| A trim removes a marker together with the wheels it lists | `TestTrimRemovesEveryKindOfItem` (the `wheelMarker` and `wheelFile` entries) |
| A grant touches each held marker, so a trim evicts by least recent use (fix F5, broke before) | `TestMarkHeldDependenciesUsed` |
| A pre-release CPython orders below its release (fix F6, broke before) | `TestEvalMarker` row `python_full_version &lt; '3.13'` on 3.13.0rc1 |
| Edges and versions are chosen per CPython fork, and a win32-only package is not reached | `TestReachedWheels`, rows for 3.12 and 3.10 |
| A registry package's extras are followed only as an edge's `extra` asks, and every extra and development group of the project is followed (fix F3, broke before) | **none** |
| A run naming a toolchain the farm's Hello holds runs with that toolchain, not the provisioned one | **none** |
| A worktree toolchain that is neither provisioned nor held stays local, naming both versions and the way forward | `TestToolchainCause` |
| A rebuilt anchor toolchain drains the listener | `TestListenerDrainCause` rows `ARebuiltAnchorToolchain` and `AnAnchorToolchainTheListenerDidNotReadAtStart` |
| The CPython install carries the `uv` on PATH into its `bin` | `TestWriteToolchainRoot_APythonInstallCarriesTheUVOnPath` |
| A system interpreter is refused as a toolchain | `TestUVInstallOf` |
| The python run settings make uv offline, with the wheel directory as find-links | `TestRunSettings` row `UVInstallsOfflineWithTheRunsToolchainFromTheFarmsWheelDirectory` |

**Findings**

1. **MEDIUM, design. The F3 extras fix has no test.**
   - Location: `internal/farmlisten/uvlock.go:787-854` (`reachedPackages`, the `current.extra` and `pkg.Source.project()` branches).
   - Commit ebc46e72d fixed F3: a registry package's extras are followed only when an edge's `extra` asks for them, and the project's optional and development groups are followed in full.
   - The only fixture is `testdata/uvlock/tree-sitter-analyzer.uv.lock`. Its README (`testdata/uvlock/README.md:15`) says the cut drops the project's optional dependencies and development groups. No edge in it carries `extra = [...]`.
   - No lock in the package's tests holds `optional-dependencies`, `dev-dependencies` or `extra = [`. A grep for them finds only `uvlock.go`.
   - So a regression in either direction passes every test. If too few packages are reached, the offline farm install fails. If too many are reached, the run can be kept local for no reason.
   - Fix: add a row to `TestReachedWheels` over a small inline lock. Its project should have one optional group and one dev group, and a registry package should have an extra that one edge asks for and a second extra that no edge asks for. Assert that the asked-for extra's package is reached and the other is not.

2. **MEDIUM, design. The listener's held-toolchain admission has no test.**
   - Location: `internal/farmlisten/socket.go:217-241` (`serveClient`, the `held` branch).
   - When the farm's Hello holds the named toolchain, the code skips the refusal and leaves `start.RunRequest.Toolchain` as the worktree's (`if !held { start.RunRequest.Toolchain = provisioned }`).
   - The only test touching `Held` is `TestToolchainCause` (`internal/farmlisten/state_test.go:59`), which tests the gate side's pre-check. Nothing drives `serveClient` with a held version.
   - If the `!held` guard regresses, the run silently gets the provisioned toolchain. The tier then runs and passes or fails under another toolchain version than the worktree's, which can land code that was never tested on its own toolchain.
   - Fix: add a row or assertion to the listener's existing socket relay test. Use a farm whose Hello reports another version, send a run request naming it, and assert that the relayed `RunRequest.Toolchain` is that version and that no refusal comes back.

No narrow test in the diff needs folding into a broad one. Each separate new test either covers a fix of something that broke before (the shared-wheel test, `TestMarkHeldDependenciesUsed`), must run non-parallel because it sets PATH (the uv-carry test), or tests a function no table already covers (`TestToolchainCause`, `TestUVInstallOf`, `TestEvalMarker`).

I created no throwaway repository.

Tool calls:
- One grep of `internal/farmserve/dependencies.go` for marker ordering, of the farmlisten tests for `Held`, and of `internal/farmlisten` for extras fixtures. My context lacked the receiver's marker-last code and the full list of test fixtures.
