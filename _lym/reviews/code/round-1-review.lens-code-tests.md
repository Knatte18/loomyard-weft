```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test that would fail if it broke.

**Per behaviour, the test that pins it**

1. A tier shell's children get a core file size limit of 0 on Unix. Pinned by `TestRunTierStartsItsShellAtLowPriorityWithCoreDumpsOff` (`internal/gatecli/tierrun_spawn_test.go:329`), whose expected output starts with `"0"`.
2. A tier shell's process group gets nice 10 on Unix, through `lowerGroupPriority` in `runTiedChild`. Pinned by the same test (`"10"`), but the pin races (finding 1).
3. A tier's exit status still comes through with the `ulimit -c 0; ` prelude. Pinned by the existing exit-code rows: `internal/gatecli/test_integration_test.go:2015` (`tt.shellExit`), `:1270` (exit 7), `:1882` (exit 9) and `:1090` (exit 3).
4. The build's exit status still comes through with the prelude. Pinned by `internal/gatecli/test_integration_test.go:2040` (build exit 1) and `:1005` (build exit 0).
5. The build shell's core limit of 0, through `build.go`'s switch to `newShellChild`. No test.
6. The build shell's nice 10, through the shared `runTiedChild`. No test.
7. Nice 10 on the memory-capped start path (`proc.RunMemoryCappedVia`, then systemd-run, then sh). No test. `tierrun_memorycap_linux_test.go` exists but asserts no priority.
8. On Windows, the shell starts in the below-normal priority class (`child_windows.go`). No test.
9. A failed `setpriority` is logged at debug level and the run goes on. No test. This is a log-only path, so it is not raised.
10. A group already at a higher nice value keeps it. No test. That is the kernel's behaviour, not the diff's, so it is not raised.

**Findings**

1. **MEDIUM, design.** `internal/gatecli/tierrun_spawn_test.go:329` — the new test can read the nice value before `lowerGroupPriority` has run, so it can fail under load.
   - Evidence: in `internal/proc/tied_linux.go:25-35`, `cmd.Start` returns while the shell is already running. `lowerGroupPriority` runs only after that, in `internal/gatecli/child.go:81`, following a `StartTime` read of `/proc` and a channel handoff. Meanwhile the command `sh -c 'ulimit -c; ps -o nice= -p $$'` (tierrun_spawn_test.go:338) starts the inner shell and `ps` right away. If `ps` reads `/proc/$$/stat` before the call, it prints `0`. The test is `t.Parallel()` and runs among loaded gate tiers, where the race is most likely.
   - The testing rules say a test that passes only most of the time is a bug.
   - Fix: have the command read its nice value only after a signal that comes after the start callback. Or assert on a process started after `runTier` has reported the start, for example one that waits for a file the test writes from a hook. Do not use a sleep.
2. **LOW, design.** `internal/gatecli/build.go:44` — no test pins the build shell's zero core limit or low priority.
   - Evidence: `TestRunBuildTimeout` (`internal/gatecli/tierrun_test.go:250-290`) and the build rows at `test_integration_test.go:1005`/`:2040` assert only timeout and exit status.
   - Reverting `build.go:44` to `exec.CommandContext(buildCtx, shellName, shellFlag, step.Command)` would fail no test.
   - Fix: add a build-step row that has the build command write `ulimit -c` and its nice value, next to the existing build tests.
3. **LOW, design.** `internal/gatecli/child.go:81` — no test pins nice 10 on the memory-capped start path, where `start` runs inside `proc.RunMemoryCappedVia` and the process is systemd-run until it execs into sh.
   - Evidence: `internal/proc/memorycap_linux.go:164-177` swaps `cmd.Path` to systemd-run before calling `start`. `internal/gatecli/tierrun_memorycap_linux_test.go` holds the memory-cap tests and none reads the nice value or the core limit.
   - Fix: add one capped-tier row to the new test, or a nice/ulimit assertion to an existing memory-cap test.
4. **LOW, design.** `internal/gatecli/child_windows.go:122-126` — no test pins the below-normal priority class, or that it survives `proc.StartTied` and the Windows memory cap.
   - Evidence: `tierrun_spawn_test.go:1` is `//go:build !windows`, and no Windows test reads the priority class.
   - Fix: a Windows test row that reads the child's priority class through `GetPriorityClass`, or accept the gap if no gate runs Windows tests.

**Tool calls**

- `grep` across `internal/gatecli/*_test.go` for build, memory-limit and exit-code tests: to find which existing rows pin exit status and the build path, which the manifest did not cover.
- `grep` for `gateslot.Tier.MemoryLimit`, the memory-cap test files, and any nice/ulimit asserts in the gatecli and proc tests: to see whether the memory-capped path's priority is pinned anywhere.
