```yaml
lens: code-correctness
outcome: reported
```

I reviewed the `areaengine` code the diff changes (task: code-correctness lens). I found no wrong result in the restriction, filter, ruleset or protocol paths. Two LOW findings are listed after the per-function list.

**Functions and cases run**

- `Restrict`
  - Case: each call fails in turn.
  - Result: correct. The order is `prctl`, then Landlock with TSYNC, then seccomp with TSYNC, on a locked thread.
  - Result: every error returns, and `ServeLauncher` returns it, so the launcher exits and no tmux starts unrestricted.
- `areaFilter`, `assemble`
  - Case: foreign arch, an x32 number, `clone3`, `read`.
  - Result: correct. The first three get ENOSYS and `read` is allowed.
  - Result: the jump offsets resolve (arch jump to refuse = 0, clone3 jump to allow = 1).
  - Result: arm64 has `foreignSyscallBit` = 0, so the bit test is skipped.
- `Ruleset`, `add`, `addRule`
  - Case: file rule on the supervisor socket, `/dev/null`, empty geometry path, file row missing from `Files`.
  - Result: correct. The directory-only mask is bits 3–13, and a file rule keeps only the execute, write, read, truncate, ioctl and resolve-unix bits.
  - Result: empty paths get no rule.
  - Result: a file row missing from `Files` is passed as a directory and the kernel refuses it, so the start fails closed.
- `CheckWrites`, `within`
  - Case: grant on `$HOME`, above `$HOME`, a sibling prefix such as `/usrx`, the creel directory.
  - Result: correct.
- `ServeLauncher`, `startProcess`
  - Case: wrong peer, a `Wait` child, `ChdirBeneath` failing.
  - Result: correct. The launcher's working directory changes only inside its serial loop.
- `Serve`, `serveConnection`, `answerLine`
  - Case: oversize line, unknown verb, non-JSON line, peer already gone.
  - Result: correct, apart from the accept-error case under finding 1.
- `Dial`, `Client.Call`
  - Case: no record, stale pid, peer pid not the recorded one, `NoDeadline`.
  - Result: correct. Nothing is sent before the peer check, and a negative timeout clears the deadline.
- `readPeer`
  - Case: `SO_PEERPIDFD` unsupported, `SO_PEERCRED` failing.
  - Result: correct. The pidfd is closed on the error path.
- `CapAdmission`, `descendsFrom`, `parentPID`
  - Case: process named like `a) b`, no `)` in the line, parent chain that loops, server pid of 0.
  - Result: correct. There is no panic, loops are caught by the `seen` map, and server 0 refuses every process in the supervisor's scope.
- `capMemory`
  - Case: kind `attach`, negative limit, pid gone.
  - Result: correct. The pidfd is opened before the checks and `exited` is polled afterwards.
- `capMemory`, limit 0
  - Result: `proc.CapScope` handles limit 0 (`limit <= 0` branches at `034-internal-proc.diff:318` and `:482`), so the supervisor passing 0 through is fine.
- `killScope`
  - Case: unlisted cgroup, attach cgroup, scope already removed.
  - Result: correct. Only recorded pane and run cgroups reach the path join, and ENOENT or ENODEV counts as done.
- `enterAttachScope`
  - Case: process carries a filter, peer exited, scope creation fails, record update fails.
  - Result: correct. A failed entry is dropped, so a retry works.
  - Result: with `PIDFD` of -1 (no `SO_PEERPIDFD`) it falls back to a pid-based pidfd without verifying identity. The 7.1 kernel floor makes that unreachable.
- `awaitAttachClient`, `endAfterExit`, `awaitExit`
  - Case: wait before entry, wait after entry, supervisor stopping, poll error.
  - Result: correct. `failure` is written before `ended` closes.
  - Result: a stopping supervisor leaves `ended` open, but waiters also watch `serving`.
- `Supervise`, `reapChildren`, `reapExited`, `runOwnChild`
  - Case: an own child that exits while it is waited on, the launcher exiting, `ensureServer` failing.
  - Result: correct. `Waitid` with `WNOWAIT` followed by the write lock leaves the own child's wait its status, and `ECHILD` ends the reaper.
  - Result: an `ensureServer` failure returns without removing the record or the socket file. A later `Dial` fails on connect and `listenOnSupervisorSocket` removes the stale socket, so this is harmless.
- `startRelay`, `endRelay`
  - Case: pidfd open fails, record update fails, relay ignores SIGTERM.
  - Result: correct. The child is killed and later reaped, and SIGKILL follows after the grace period.
  - Result: `--prime <name>` matches the relay command's `--prime <name>` flag (`042-internal-slackcli-part1.diff:459`).
- `HostProcesses`, `LockHolder`, `HostTmuxServer`
  - Case: process gone mid-scan, a waiter line (`->`), a POSIX lock, a refused socket.
  - Result: correct.
- `OpenBeneath`, `DialBeneath`, `ChdirBeneath`
  - Case: leaf link, directory link, `..` escape.
  - Result: correct. A failed `ChdirBeneath` leaves the working directory unchanged.
- `Env`, `ClientEnv`
  - Case: host secrets, `LYM_*` marks, duplicate `LYM_AREA_DIR`.
  - Result: correct.
- `refreshTimes`
  - Case: failure on one directory.
  - Result: correct. `lastRefresh` stays unchanged, so the next tick retries.

**Findings**

1. LOW, `design`: `internal/areaengine/protocol.go`, `Serve`. Any `AcceptUnix` error other than context cancel makes `Serve` return an error. A transient one such as `EMFILE` or `ECONNABORTED` then makes `Supervise` return (`internal/areaengine/supervisor_linux.go`, `case err := <-served`). The supervisor dies while its tree lives, and every verb fails until `lym area stop`. A retry on temporary errors would keep it up.
2. LOW, `design`: `internal/areaengine/supervisor_linux.go`, `Supervise`. `os.MkdirAll(cfg.StateDir, 0o700)` does not tighten an existing state directory's mode. The `stateDirMode` doc says no other user can reach the socket, which holds only for a directory this call created. The socket file itself is created under the default umask.

**Tool calls**

1. Grepped the areacli diff for `RelayArgv` and the proc diff for `CapScope`. My context lacked how the relay argv is built and how `CapScope` handles limit 0.
2. Grepped the slackcli, proc and slackengine diffs for the `--prime` flag and limit-zero branches. My context lacked the relay's `--prime` flag semantics and the proc limit handling.

No throwaway repositories were created.
