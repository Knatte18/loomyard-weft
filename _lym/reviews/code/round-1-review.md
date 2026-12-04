---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/testkit/farmkit/apt.go:17
    summary: "The diff names the apt-get recordings directory a second time: farmkit's aptRecordingsDir (\"internal/farmserve/testdata/apt-get\") beside farmserve's own aptRecordingsDir (\"testdata/apt-get\"), which recordedAnswer still reads; PATTERN-code-conventions asks for one named constant per path."
    fix: "In internal/testkit/farmkit/apt.go, add an exported `func AptRecordingsDir(t testing.TB) string` that returns `filepath.Join(root, filepath.FromSlash(aptRecordingsDir))` from scankit.ModuleRoot, failing with t.Fatalf on its error as AptStandIn does now, and have AptStandIn call it in place of its own ModuleRoot lookup. In internal/farmserve/apt_integration_linux_test.go (package farmserve, which already imports farmkit), delete the const aptRecordingsDir and its comment, and in recordedAnswer replace `filepath.Join(aptRecordingsDir, name, file)` with `filepath.Join(farmkit.AptRecordingsDir(t), name, file)`. recordedAnswer is that constant's only other reader in farmserve."
---

### [BLOCKING] The apt-get recordings directory is declared twice

**Location:** `internal/testkit/farmkit/apt.go:17`

**Issue:** The moved stand-in brings its own constant, `aptRecordingsDir = "internal/farmserve/testdata/apt-get"`.
`farmserve` keeps `aptRecordingsDir = "testdata/apt-get"` at `internal/farmserve/apt_integration_linux_test.go:31-32`, which `recordedAnswer` reads at line 336.
Two constants in two packages now name one directory.
`PATTERN-code-conventions` ("Named constants") asks for a path that can go stale to be one named constant, declared once and referenced everywhere.
When the recordings move, the `farmkit` copy fails only inside the stand-in script's `cat`, far from the cause.

## Rejected

- No finding on the focus question of a post-install dpkg check: `machine.provision` (`internal/farmserve/provision.go`) runs only `toolBelowFloor` on git and tmux after an install that exits 0, and never re-reads the dpkg status. So with the stand-in the lease does not depend on whether the host holds `libicu-dev`.
- No finding on `AptStandIn`'s behaviour for its callers.
  - The module-root path resolves to the same absolute path that the old cwd-relative `filepath.Abs` gave from `internal/farmserve`.
  - `testing.TB` accepts every caller's `*testing.T`.
  - Mode `0o700` is enough, because both `StartFarm` and `StartRootFarm` run the server as the owner uid: root of the namespace maps to the test's uid.
  - The temp dir lives under `os.TempDir()`, which the root farm's tmpfs mounts over `/srv` and `/var/lib` do not shadow.
  - The map order of the two answer files does not matter.
- Nothing is left unused in `apt_integration_linux_test.go`. `os`, `filepath` and `strings` are still used by the contract test and `recordedAnswer`, as is `aptRecordingsDir` (see F1). The header comment no longer places the stand-in in the file. `go vet` is clean on all three packages.
- The test doc's claim that "the run finds only the libraries the machine holds" holds, because the stand-in installs nothing.
- The `Root-Cause:` trailer names the defect the diff removes: `startRootFarm` passed no `-test-apt-get`. The board entry's Idea offers the stand-in as one of its two alternatives.
- Test economy: the diff adds no test. It moves the helper and wires one existing test.
- The change description's `two-way` door and `tests` blast radius match the diff, which touches only test files and a test kit.
