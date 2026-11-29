```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running concrete cases through each function and branch the diff adds or changes.

**Cases run**
- `newShellChild` (Unix), empty command: the shell gets `"ulimit -c 0; "`, which is valid and exits 0, the same as `sh -c ""` before. **Correct.**
- `newShellChild` (Unix), a normal tier command `go test …`: dash still execs the last command of an `a; b` list, so the go process keeps the shell's pid and group, and the exit status is unchanged. **Correct.**
- `newShellChild` (Unix), a command that is already a syntax error (for example one opening with `;`): it stays a syntax error after the prefix. **Correct.**
- `newShellChild` (Unix), the recorded command text: the record appends `command`, not `cmd.Args` (`tierrun.go:615`), so the prefix is never recorded. **Correct.**
- `newShellChild` (Unix), the memory-capped scope path: `cmd.Args[1:]` (`-c`, prefix plus command) is passed on through `scopeStartScript` unchanged (`memorycap_linux.go:166-167`). **Correct.**
- `newShellChild` (Windows): `CreationFlags` is set to `BELOW_NORMAL_PRIORITY_CLASS`.
  - Nothing in gatecli writes `SysProcAttr` afterwards; `Detach` is only on the detach-front command.
  - `Tied.startPlatform` on Windows does not touch `SysProcAttr` (`tied_windows.go:14-35`).
  - The job object sets no priority-class limit (`namedjob_windows.go:31-35`), so the class survives being added to the job.
  - **Correct.**
- `lowerGroupPriority` (Unix), `pgid` equal to the child's pid: on both start paths `PGID` is the pid (`tied_linux.go:33`), and `Setpgid` is forced (`tied_linux.go:19`).
  - Plain path: `PGID` is the shell's own group.
  - Scope path: `systemd-run` execs, so the pid and group are unchanged.
  - Data-limited path: it uses the same start function.
  - `PGID` is never 0 and never the gate verb's own group, because a failed `Start` returns before the call. **Correct.**
- `lowerGroupPriority` when the group is already at nice 15: Linux returns `EACCES` for members it may not lower, the error is logged at debug level, and the group keeps 15, as the doc says. **Correct.**
- `lowerGroupPriority` when the child has already exited and been reaped (`tied_linux.go:35` runs `Wait` right after the handoff): the call gets `ESRCH` and logs at debug level. The pid could only be reused after a pid_max wraparound, which takes far longer than this window. **Correct.**
- `lowerGroupPriority` (Windows), no-op: the class was already set at creation. **Correct.**
- `runTiedChild` start closure: `lowerGroupPriority` runs after `tied.Store` and before `started`, and a cancel that comes first still finds the handle. **Correct.**
- `runBuild` and `runInvocations`: they switch to `newShellChild` with the same `ctx`, `Dir` and `Env` assignments as before. **Correct.**
- `TestRunTierStartsItsShellAtLowPriorityWithCoreDumpsOff`, run with the test process at nice 0: there is a race, so the result can be wrong (F1).

**Findings**

F1 — MEDIUM — design — `internal/gatecli/tierrun_spawn_test.go:205-220`
- **Summary:** the test's `ps` can read nice 0 before `lowerGroupPriority` has run, so the test can fail when its own process runs at nice 0.
- **Evidence:** `cmd.Start` returns once the shell has exec'd (`tied_linux.go:26`). The tying goroutine then reads `StartTime` and hands off over a channel (`tied_linux.go:32-34`). The receiving goroutine stores the handle and only then calls setpriority (`child.go` start closure). Meanwhile the shell forks the inner `sh`, which forks and execs `ps`, and `ps` reads `/proc/$$/stat`. Nothing makes the child wait for the call. When the CPU is saturated, the receiving goroutine can be delayed past those few milliseconds, and `ps` prints 0.
- **Production impact:** none. The group call still reaches every member, so only the test's read is racy.

Note for the code-tests lens: under `lym gate test`, the test binary already inherits nice 10 and core limit 0 from its own tier shell. So the child reads `0` and `10` even with `lowerGroupPriority` and the `ulimit` prefix removed, and through the gate the test cannot fail when either piece breaks.

Tool calls:
1. Searched gatecli for later `SysProcAttr` and `HideWindow` writes, and read `createKillOnCloseJob`'s limit flags. My context lacked both, and I needed them to settle whether the Windows priority class survives the tying and the job.
