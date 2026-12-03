```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds, find the test that pins it, and flag redundant narrow tests.

**Per critical behaviour, the test that pins it:**
- **A new distribution is opened under umask 077** (`storeToolchain` → `openToEveryUser(dist)`, provision.go:550).
  - Pinned by `TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask/ANewVersion` (toolchainmode_linux_test.go:175, 190-199).
  - Without the walk, the unpack makes `dotnet` 0700 and the `sdk` directories 0700 under the 077 umask (unpack.go `writeEntry` creates them at 0755 masked and the file at its tar mode masked), so the assertions fail.
- **A kept copy with closed modes is opened by a send** (provision.go:556-557, the added entry "A kept toolchain with closed modes is repaired").
  - Pinned by the `AVersionKeptWithClosedModes` iteration of the same test (toolchainmode_linux_test.go:176-180).
  - Its setup closes each path with `mode.Perm()&^0o077`, which keeps `dotnet.dll` at 0600, so a return of `nil` on the kept branch leaves 0700/0600 modes and the test fails.
- **Kept copies are opened at a root-mode start** (serve.go:447-452).
  - Pinned by `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary`'s new `kept` entries (rootprep_linux_test.go:82-96).
  - Without the loop, `kept`, `kept/sdk` and `kept/dotnet` stay 0700. This test also pins the distribution root at 0755, which the store test does not assert.
- **Classification by mode**: owner-executable files become 0755 and other files 0644 (provision.go:582-585).
  - Pinned by the `dotnet` 0755 and `sdk/8.0.100/dotnet.dll` 0644 rows in `wanted` (toolchainmode_linux_test.go:163-168).

**Test economy checks:**
- The new test is no row of `TestStoreToolchainKeepsADistributionOnlyWithItsProgram` (toolchainstore_test.go:19-77), and that is right: that table runs in parallel, and the umask belongs to the whole process. The new test is not parallel and its doc comment names the umask as the state that keeps it so (toolchainmode_linux_test.go:22), as PATTERN-test-speed's "Tests run in parallel" rule asks.
- Go holds paused top-level parallel tests until the sequential tests have finished, so the umask cannot reach another test of the package's parallel set.
- The two send cases share one test function rather than two tests. The rootprep addition extends an existing test rather than adding one.

**Findings:** none.

Tool calls:
1. `sed -n 1,95p internal/farmserve/toolchainstore_test.go`: the existing `storeToolchain` table test, to judge whether the new test duplicates it or could be a row in it. The manifest named the file but my context held only grep lines from it.

No throwaway repository created.
