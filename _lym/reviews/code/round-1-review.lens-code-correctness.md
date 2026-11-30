```yaml
lens: code-correctness
outcome: reported
```

I traced every function and branch the diff adds or changes in `internal/proc` and `internal/gatecli` with a concrete input, for the code-correctness lens. One MEDIUM and two LOW findings.

**Functions and branches, the case run, the verdict**

- `scopeArgs`:
  - limit 0: gives `CPUWeight=1` and `OOMPolicy=continue`, with no `MemoryMax` and no `MemorySwapMax`. Correct.
  - limit > 0: gives the old args plus `CPUWeight`. Correct.
  - The probe at `probeMemoryCap`: the same args as before plus the weight. Correct.
- `runScopedPlatform`:
  - limit 0 with no starter: `startAndWait`, in place, at the nice value. Correct.
  - limit 0 with a starter and `cmd.Env` holding `XDG_RUNTIME_DIR=/run/user/1000`: `ownMemoryMax` gives 8 GiB, the scope gets `MemoryMax` 8 GiB, the script checks 8589934592 and it matches. Correct.
  - limit 0 with own `memory.max` = `max`: 0 is carried, `wantMax` = `max`, no `MemoryMax` is set, the scope reads `max` and it matches. Correct.
  - limit 0 with the starter's run failing to reach the bus: wraps `ErrMemoryCap`, which becomes a refusal. See F2.
  - limit > 0: unchanged path. Correct.
- `namesUserBus`:
  - nil env: reads `os.Environ`. Correct.
  - `DBUS_SESSION_BUS_ADDRESS=` with an empty value: false. Correct.
  - `runTiedChild` always passes a non-nil env. Correct.
- `ownMemoryMax`:
  - Unreadable `/proc/self/cgroup`, root cgroup with no `memory.max`, or `max`: returns 0, so no limit. Correct.
  - Numeric value: carried, already page-aligned. Correct.
  - Swap is not carried. See F3.
- `runMemoryCapped` at limit 0:
  - The `wantMax` string `max` and the error message "under a memory.max of max" are correct.
  - Pipe creation fails: `ErrMemoryCap` with `cmd.Process` nil, and the `ErrMemoryCap` branch is checked before the "could not start the shell" branch. Correct.
  - A tier or build timeout, or a signal cancel, before the command runs: `cancelled` is set, a plain error returns, and no refusal is raised. Correct.
  - A kernel OOM kill at the carried cap: `oomKilled` is true, `killScope` runs and `treeKilled` is true, but the caller drops it. See F1.
  - The process cap SIGKILLs the shell, which carries `LYM_GATE_TEST_PID`: `killed` is set and the scope is emptied. Correct.
- `runTiedChild`, with `capKilled = treeKilled && memoryLimit > 0`:
  - With `memory_mb`: unchanged. Correct.
  - Without it: the kill is erased. See F1.
  - `lowerGroupPriority` still sets the nice value on the PGID of `systemd-run`, and the shell `systemd-run` becomes inherits it. Correct.
- `runBuild`'s `ErrMemoryCap` branch: with `e.ctx` live and no scope, the refusal is correct. Under a build timeout, `cancelled` is set, no error wraps `ErrMemoryCap`, and the timed-out path follows. Correct.
- `runInvocations`, `MemoryMB == 0` branch: gives `scopeStartRefusal`. When `MemoryMB > 0`, `tierMemoryCapRefusal` is unchanged. Correct, with F2 on the uncarried case.
- Windows `runScopedPlatform`: limit 0 runs in place, limit > 0 runs in the job object. Correct.
- `startAndWait`: a start error comes back unwaited, otherwise the wait's error. Correct.

**Findings**

F1. MEDIUM, design. `internal/gatecli/child.go:92-93`
A kernel OOM kill at the carried cap is reported nowhere.
- `runMemoryCapped` sees the kill and empties the scope (`internal/proc/memorycap_linux.go:254-261`).
- `runTiedChild` then forces `capKilled` false for a `memoryLimit` of 0.
- So `runInvocations` writes no stop line and logs `memory_cap_kill` false (`internal/gatecli/tierrun.go:660-664`).
- The tier fails as an unexplained SIGKILL of a test binary or the shell.
- Before this change, such a kill hit the pane scope, and reed's OOM notice told the parent orch.
- That notice now skips the kill, because it reads only `lym-pane-*` cgroups (`internal/reedcli/oomnotice.go:89`) and the kill lands in a `run-*.scope`.
- Fix: return the carried-cap kill and give the run a line, in its log and failure report, naming the session's memory cap carried into the scope. Keep it distinct from the `memory_mb` cap line, and do not rerun.

F2. LOW, design. `internal/proc/memorycap_linux.go:146-155`, `internal/gatecli/build.go:54-55`, `internal/gatecli/tierrun.go:676-677`
An uncapped shell whose scope fails to start is refused even when no cap is carried.
- When `ownMemoryMax()` is 0, for a verb whose cgroup sets no `memory.max`, a run in place loses nothing.
- Yet `scopeStartRefusal`'s stated reason, "keeps the memory cap of the session", does not apply there (`internal/gatecli/tierrun.go:411-412`).
- The bus is judged only from env entries in `cmd.Env` (from `gateEnv(os.Environ(), hubEnv)`, `internal/gatecli/run.go:172`). So a stale or overridden `XDG_RUNTIME_DIR` or `DBUS_SESSION_BUS_ADDRESS` turns a build or tier that ran before into a refusal.
- That refusal's way forward ("run from a session that reaches the systemd user manager") does not fit a hub env override.
- Fix: when the carried limit is 0, fall back to the run in place on a scope that never ran the command. Or keep the refusal only when a cap is carried.

F3. LOW, design. `internal/proc/memorycap_linux.go:130-132` with line 152
A carried cap always adds `MemorySwapMax=0`.
- The verb's own cgroup may allow swap: outside a reed pane, for example an operator's terminal scope with a `MemoryMax` and default swap.
- There the new scope is stricter than the cgroup it leaves, and is killed earlier.
- A reed pane scope sets swap 0 (`internal/proc/processscope_linux.go:87-88`), so panes match.
- Fix: carry `memory.swap.max` as well, or set swap 0 only for a limit above 0 that the caller passed.

Two things I judged correct per the board entry and did not raise:
- Only the verb's own `memory.max` is carried. A limit set above the verb's own cgroup, or its `memory.high`, is not.
- The pane and the tier scope now each hold a full cap, rather than sharing one.

Tool calls:
1. Grepped `internal/gatecli`, `gateslot` and `testkit` for `XDG_RUNTIME_DIR`, `DBUS_SESSION_BUS_ADDRESS`, `runProcessCap` and `os.Environ`. My context did not show how the tier env is built or what the process cap is.
