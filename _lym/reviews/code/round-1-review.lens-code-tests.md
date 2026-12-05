```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Critical behaviours and the tests that pin them**
- A new run directory's home holds `.dotnet/corefx/Runtime/SharedMemory/.dotnet/shm` with mode 0700. This guards against a lost run, since a farm .NET command fails on ENOENT. Pinned by `TestRunDirectory_HomeHoldsTheDotnetSharedMemoryDirectory/NewRun` (`internal/farmserve/ramroot_test.go:22`), which takes its expected path from a literal and fails on the base.
- An emptied run directory (`runDir.empty`, the follow-up run of a lease) gets the directory back. Pinned by the `EmptiedRun` row (`ramroot_test.go:27-31`), which checks both presence and mode. The tier1 `checkCleanedUp` → `checkHomeHoldsOnlyToolchainDirs` checks presence again, but not mode (`runsession_integration_linux_test.go:179-181, 192-226`).
- `empty` keeps no file left in the home by an earlier run, only the toolchain directories, so a follow-up run starts clean. Pinned by `checkHomeHoldsOnlyToolchainDirs` (`runsession_integration_linux_test.go:216-219`). It is reached from the existing tier1 session tests that call `checkCleanedUp` (lines 351, 407, 427, 454, 467, 500).
- A `dotnet` probe that runs and errors fails the .NET fixture tests instead of skipping them. This is test code: the farm .NET test itself pins it when it runs (`farmdotnet_integration_linux_test.go:177`). No test-of-test is due.
- `makeWorkDirs` returns a `MkdirAll` failure, and `newRun` then removes the directory. This is no critical behaviour, so its missing test is no finding.

**Findings**

1. LOW, consistency: `internal/farmserve/runsession_integration_linux_test.go:195-200`. `checkHomeHoldsOnlyToolchainDirs` builds its expected set by calling `languageHomeDirs()`, the same function `makeWorkDirs` uses to create the directories. A regression that drops a toolchain's home directory from that list would still pass this check. The tier0 test's literal path catches that regression, so the loss is small. The fix is to state the expected tree independently, for example the literal `.dotnet/...` chain. Another option is to narrow the helper to "no file in the home" and leave which directories exist to the tier0 test.
   Evidence: `runsession_integration_linux_test.go:196`; `ramroot.go:169`.

2. LOW, consistency: `internal/farmserve/ramroot_test.go:147-153` (`EmptiedRun` row). The overlap with the tier1 cleanup check is partial and justified: the row adds the mode, which tier1 does not check, and it runs offline at tier0. Its `os.RemoveAll(filepath.Join(run.path, "home", ".dotnet"))` before `run.empty()` is redundant, because `empty` removes every entry of the run directory itself (`ramroot.go:179-188`). The step suggests a precondition the row does not need. The fix is to drop the line.
   Evidence: `ramroot_test.go:29-30`; `ramroot.go:181-186`.

Not in my lens: `checkCleanedUp`'s doc comment (`runsession_integration_linux_test.go:108`) still says the run directory holds "only the empty directories a run works in". The home is no longer empty, so the comment is stale.

**Tool calls**
- One `grep` of `newRun`, `makeWorkDirs` and `.empty()` across the farmserve tests, plus `runner_integration_linux_test.go:40-70`. I needed to know whether an existing test already covers the run directory's layout, so I could judge redundancy; my context did not have that.

No throwaway repositories were created.
