```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, meaning everything outside the changed lines that the diff's changes force.

**List: per change, the set found**

1. **New variable `LYM_VIEW_LISTENER` (`ListenerEnv`)**
   - Setter `internal/hubview/run.go:195`: covered.
   - Reader and unset `internal/viewcli/cli.go:174,182`: covered.
   - Child-environment filter `sessionEnvNames` (`internal/hubview/actions.go:57-67`, applied at line 421 through `childEnv`, used by `runaction.go:134` and `header.go:262`): **not covered**, F1.
2. **`beforeExec` hands the socket on, `execFailed` closes the duplicate**
   - Production caller `selfexec.Watcher.CheckWith` reads `os.Environ()` after `beforeExec`, so both variables reach the new image: covered.
   - Under `go test` or after an exec error it calls `failed`, which closes the duplicate: covered.
   - `selfexec` docs do not describe listeners: nothing to change.
3. **`Options.Inherited` and `listenForMode`**
   - The one production constructor, `serveOptions`, sets it: covered.
   - Test constructors `runOptions` and `runOptionsOver` leave it nil, which is valid: covered.
4. **`Options.Listen` must implement `syscall.Conn`**
   - `net.Listen` returns a `*net.TCPListener`: covered.
   - `heldListener` embeds `*net.TCPListener`, so it has `SyscallConn`: covered. No remaining test takes it to `beforeExec`.
5. **Behaviour "port stays bound across the exec"**
   - `docs/hub-view.md:31-33` and `internal/hubview/doc.go`: covered.
   - The dev-mode line "keeps the directory and its port" in `docs/hub-view.md`: still true.
   - `open.go`'s comment that a replacing server frees its lock for a moment: still true, since the lock is still released.
   - `header_linux_integration_test.go:138-145` (`sameServer`), reached from `TestViewHalts_HeaderSwitchesAndInboxActionsAct`: still correct unchanged.
   - `newHeldPorts` and its comment: still used by, and accurate for, `DevServeKeepsItsOwnPortAndTheDevMarks`.
   - `docs/research/README.md:307` and `farm-new-cpu-gate-times.md:12` ("two restart tests now hold their port across a restart"): still true on Unix. On Windows, see F3.
6. **Rewritten `TestRun` subtest**
   - Failed exec, kept token, port and outcomes, lock state: covered.
   - Exact set of `Setenv` calls: **loosened**, F2.
   - Windows port hold: **lost**, F3.
7. **Rules**
   - `PATTERN-hub-view`: its text describes no listener lifetime, so nothing is stale. No new HTTP server is started.
   - `PATTERN-child-processes`: `ReapInheritedChildren` still runs before the server starts a child.
   - Declared PATTERN changes: none.
   - Stencils: none touched, and my search found none that describes this behaviour.
   - Commit message: `Root-Cause:` names the defect the diff removes. There is no `Pattern-Departure:` or `Loosened-Check:` trailer.

**Findings**

- **F1. LOW, consistency, `internal/hubview/actions.go:66`.**
  `ReexecEnv` is in the list of variables dropped from an action child's environment, but its new sibling `ListenerEnv` is not.
  - Evidence: `actions.go:57-67` and `421`; `run.go:195` sets the variable in the server's own environment.
  - Impact is limited: `serveOptions` unsets it at start, and `lifecycle.check` refuses new actions before `beforeExec` runs. I found no live path that leaks it today.
  - Fix: add `ListenerEnv` beside `ReexecEnv`.

- **F2. LOW, consistency, `internal/hubview/run_test.go:462`.**
  The old subtest asserted that the `Setenv` calls were exactly `["LYM_VIEW_REEXEC=1"]`. The new one checks only that key's value, so an unexpected extra variable passes, and no `Loosened-Check:` trailer covers it.
  - Evidence: the removed `slices.Equal(environment, want)` in the `run_test.go` diff, against lines 462-463. `ListenerEnv` is exercised indirectly through `InheritListener` at line 447.
  - Fix: assert the exact key set, `LYM_VIEW_REEXEC` plus `LYM_VIEW_LISTENER` on Unix and `LYM_VIEW_REEXEC` alone on Windows.

- **F3. LOW, design, `internal/hubview/run_test.go:414` and `482`.**
  The subtest dropped `newHeldPorts(t).Listen`. On Windows `inherited` stays nil, so the second server reopens the port with plain `net.Listen`, yet the test still asserts the same port. That brings back, on Windows, the port-gap flake the held ports were added to remove.
  - Evidence: the removed `opts.Listen = newHeldPorts(t).Listen` and `again.Listen = opts.Listen` in the diff; the Windows early return in `CheckBinary`; the port assertion on the next server's state. Read from the code, not run on Windows.
  - Fix: keep the held `Listen` for both servers on Windows only. On Unix it would hold the port by itself and so mask the check that the port is held at the exec.

**Tool calls (2)**

1. Searched for `sessionEnvNames` and `LYM_VIEW_REEXEC` and read `startChild` in `runaction.go`: my context showed the list but not where it is applied.
2. Searched docs, pattern and contracts for text on the view server's port or re-exec, read the dev-mode section of `docs/hub-view.md`, and searched for environment uses in both packages: my context held only part of that doc and no search of the research docs or stencils.

I created no throwaway repository and changed no file.
