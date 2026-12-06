```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens. I made one read-only search and created no throwaway repository.

**Critical behaviours and the tests that pin them:**
1. **A fetched wheel is checked against the lock's SHA-256, and a mismatch leaves no file.** `writeWhole` and `fetchWheel` in `internal/farmlisten/uvlock.go`. Without the check, a corrupt or substituted wheel could reach the farm. No test pins it.
2. **A package's marker is written after its wheels, and travels after them in the dependency stream.** `holdWheels` and `uvLockDependencies.archive`. If this breaks, the farm can read a package as held while its wheels are partial. On the farm side, `TestIsDependencyFile` row `PythonAMarker` pins the layout's `isMarker`. The hub side, the archive order and the marker written last, has no test.
3. **A trim removes the marker before the wheels it lists.** `removeItem`, `itemHeldWheels` case, in `internal/farmserve/trim.go`. `TestTrimRemovesEveryKindOfItem` checks only that both are gone, and `TestCacheItemsOfEachLanguage` pins how the files group into one item. The removal order has no test.
4. **The listener admits a run whose toolchain the farm's Hello reports holding, relays it with that toolchain, and still refuses any other version.** `serveClient` in `internal/farmlisten/socket.go`, with `hold` and `drop` setting `record.Held`. A break here runs a tier on the wrong toolchain or wrongly refuses runs. No test pins it.
5. **Wheel and marker paths stay inside the wheel root.** `WheelHeldFile`, `WheelFile` and `isWheelRootFile`. Pinned by `TestHeldFiles` rows `PythonAVersionWithASlash` and `PythonANameWithASlash`, and `TestIsDependencyFile` row `PythonAWheelBelowTheWheelDirectory`.
6. **A system interpreter is refused as a toolchain, and the toolchain version is formed from both programs.** Pinned by `TestUVInstallOf`.
7. **Marker evaluation and the reach over true edges, with the three-tag wheel filter.** Pinned by `TestReachedWheels` and `TestEvalMarker`.
8. **`ToolchainCause` keeps a run local, naming both versions and the way forward.** Pinned by `TestToolchainCause`.
9. **A rebuilt anchor toolchain drains the listener.** Pinned by `TestListenerDrainCause` row `ARebuiltAnchorToolchain`.
10. **`farmBar` keeps a Python tier local when there is no `uv.lock`.** Pinned by `TestFarmBar`, row "a python hub whose worktree holds no uv.lock stays local".
11. **The caller's `uv` is carried into the install's `bin`.** Pinned by `TestWriteToolchainRoot_APythonInstallCarriesTheUVOnPath`.

**Findings:**

- **F1 — MEDIUM, design. `internal/farmlisten/uvlock.go#writeWhole`.** No test pins the SHA-256 check on a fetched wheel, or that a mismatch leaves no file in the wheel root. Nor does any test pin that `archive` lists the marker after its wheels. Evidence: no test references `fetchWheel`, `holdWheels`, `writeWhole` or `uvLockDependencies` (grep over `internal/**/*_test.go`). The fix is a tier0 test that serves wheels from an `httptest` server, one of them with a wrong hash. It drives `DependencySource.Archive` and asserts the mismatch error, that no file is left, and that the marker comes last in the archive's file list.
- **F2 — MEDIUM, design. `internal/farmlisten/socket.go#serveClient`.** No test pins the new admission of a held toolchain. That covers a named toolchain in `record.Held` being relayed with its own version and not replaced by the provisioned one, and any other version still being refused. Evidence: socket.go hunk at lines 343–363 of piece 003; no test references `record.Held` or the refusal text "this listener provisioned the farm with".
- **F3 — LOW, design. `internal/farmserve/trim.go#removeItem`.** The `itemHeldWheels` removal order (marker first) is the stated guard against a run reading a package as held while its wheels go. `TestTrimRemovesEveryKindOfItem` (trim_test.go lines 322–340 of piece 007) asserts only that both files are gone, so swapping the order would pass.
- **F4 — LOW, consistency. `internal/gatecli/farmchoice_test.go#TestFarmDependencies`.** Row `APythonHubWithNoUVLockKeepsTheRunLocal` duplicates two tests. `farmDependencies` passes `WorktreeDependencies`' error through unchanged, so the row adds nothing beyond `TestWorktreeDependencies` row `PythonWithNoUVLockIsRefused` (`dependencies_test.go`) and the `TestFarmBar` python row. Drop it.
- **F5 — NIT, consistency. `internal/farmlisten/uvlock_test.go#TestEvalMarker`.** Several rows only repeat what `TestReachedWheels` already catches through the recorded lock:
  - `sys_platform == 'win32'`: `pywin32` is not reached.
  - `python_full_version >= '3.11' and python_full_version < '3.13'`: the CPython 3.12 row's choice of `networkx` 3.6.1.
  - `python_full_version >= '3.10.2' and python_full_version < '3.11'`: the 3.10.12 row.

  Drop them and keep the rows the lock does not exercise: the `platform_machine` pair, `== '3.14.*'`, `extra`, and the unclosed-string error.

Tool calls:
1. Grep of the test files for `fetchWheel`, `holdWheels`, `writeWhole`, `uvLockDependencies` and `Held`, for the provisioned-toolchain refusal text, and for the test functions of `TestFarmDependencies` and `dependencies_test.go`. My context had the diff's tests but not whether tests outside it already cover the fetch, the held-toolchain admission and these rows.
