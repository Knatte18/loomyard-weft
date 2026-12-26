---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubview/run.go#listenForMode
    summary: The server serves on an inherited socket without checking that it is on the port the previous state record names, so a socket left over from an older replacement moves the server off the port its open pages use.
    fix: "In `listenForMode`, use `opts.Inherited` only when its `*net.TCPAddr` port equals `wanted`. When it is non-nil on another port, close it, write a line to `opts.Log`, and fall through to `listenLoopback` as when `Inherited` is nil. Change the function's doc comment and that of `Options.Inherited` to say that the listener is used only when it is on the previous server's port for this mode. Add no test."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubview/run_test.go:462
    summary: The old subtest asserted the exact Setenv calls; the new one checks only the value of LYM_VIEW_REEXEC, so an unexpected extra variable passes, and no Loosened-Check trailer covers it.
    fix: "In the subtest `AReexecHandsOnThePortAndIdentityAndAFailedOneEndsTheServer`, keep the check of the `LYM_VIEW_REEXEC` value and also assert the exact key set of `environment`. Compare `slices.Sorted(maps.Keys(environment))` with `[]string{\"LYM_VIEW_LISTENER\", \"LYM_VIEW_REEXEC\"}`, or with `[]string{\"LYM_VIEW_REEXEC\"}` when `runtime.GOOS` is `windows`, and import `maps`. Unverified: that the check fails when `beforeExec` sets another variable."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubview/run_test.go#TestRun
    summary: On Windows the rewritten subtest hands on no socket and no longer uses newHeldPorts, so the next server reopens the port with net.Listen and the same-port assertion depends on the port gap again.
    fix: "In the subtest `AReexecHandsOnThePortAndIdentityAndAFailedOneEndsTheServer`, set `opts.Listen = newHeldPorts(t).Listen` before the first `startRun`, only when `runtime.GOOS` is `windows`, with a comment that no socket is handed on there. Set `again.Listen = opts.Listen` beside `again.Inherited`; on Unix it stays nil. Do not hold the ports on Unix, since a held port would hide a handover that does not work. Unverified: a run on Windows."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubview/actions.go:66
    summary: sessionEnvNames drops ReexecEnv from an action child's environment but not its new sibling ListenerEnv.
    fix: "Add `ListenerEnv,` after `ReexecEnv,` in `sessionEnvNames`. Both constants are in package `hubview`. Add no test."
  - id: F5
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/hubview/run.go:195
    summary: When setting LYM_VIEW_LISTENER fails, the duplicated descriptor stays open unnamed, so the replacement cannot bind the port again and moves to another one.
    fix: "In `beforeExec`, when `opts.Setenv(ListenerEnv, ...)` fails, call `closeDescriptor()` after logging. Assign `closeKept = closeDescriptor` only when the Setenv succeeded, so that `execFailed` does not close the same descriptor number a second time."
---

# Code review, round 1

The diff makes the change the goal asks for.
The server duplicates its listening socket before the exec and names it in `LYM_VIEW_LISTENER`, and the new process serves on it.
Windows keeps its path.
No finding blocks.

What I ran:

- `lym gate test ./internal/hubview ./internal/viewcli`: tier0, 144 passed, 8 skipped, none failed.
- `TestViewHalts_HeaderSwitchesAndInboxActionsAct` in tier1, which execs the built binary: passed.
- `GOOS=windows go vet` over both packages: clean.
  The Windows branch was not run.

### [LOW] An inherited socket is used whatever port it is on

**Location:** `internal/hubview/run.go`, `listenForMode`

**Issue:** A server on port P is replaced by a binary without this change.
That binary neither reads nor unsets `LYM_VIEW_LISTENER`, and the descriptor stays open in it.
It finds P bound, moves to P2 and records P2.
When a binary with this change replaces it later, `serveOptions` takes the old socket over and the server moves back to P, while the open pages point at P2.
`InheritListener` checks only that the address is TCP, and `listenForMode` never compares the port with `wanted`.
This was read from the code and not run.

### [LOW] The re-exec subtest no longer pins the environment it hands on

**Location:** `internal/hubview/run_test.go:462`

**Issue:** The review base compared all `Setenv` calls with `LYM_VIEW_REEXEC=1`.
The new subtest records a map and checks one key, so a third variable would pass.
The commit carries no `Loosened-Check:` trailer.

### [LOW] The Windows branch of the re-exec subtest has the port gap again

**Location:** `internal/hubview/run_test.go`, `TestRun`

**Issue:** The old subtest held the port between its two servers with `newHeldPorts`.
On Windows `inherited` is nil and both servers now use `net.Listen`, so another process can take the port in between.
The subtest still asserts the same port on the next server.

### [LOW] The new variable is missing from the list dropped from action children

**Location:** `internal/hubview/actions.go:66`

**Issue:** `ReexecEnv` is in `sessionEnvNames`, and `ListenerEnv` has the same role and is not.
No live path leaks it today: `serveOptions` unsets it at the start, and no action starts once the server is closing.
The list should still treat the two alike.

### [NIT] A failed Setenv leaves the duplicate open without a name

**Location:** `internal/hubview/run.go:195`

**Issue:** The branch only logs.
The replacement then holds a listening socket it does not know of, so it cannot take the port again, which the path without a handover could.
`os.Setenv` does not fail for this name in practice.

## Focus questions settled

- **Descriptor lifetime.** `execFailed` closes the duplicate, and a successful exec hands it to the replacement.
  The failed `Setenv` is the one path that leaves it open unnamed (F5).
  A child started by another goroutine in the short window can inherit it; see `## Rejected`.
- **Takeover.** A malformed value touches no descriptor, and a descriptor that is not open gives an error; both fall back to opening the port.
  A leftover socket on another port is F1.
  When `Run` returns early it does not close `Options.Inherited`, but `runServe` then returns and the process exits.
- **Port and mode.** The replacement keeps `os.Args`, so the mode is the same.
  In a direct handover the inherited port equals `previous.Port`, or `previous.DevPort` in dev mode, and the exclusion rules hold.
- **`syscall.Conn`.** `net.Listen` returns a `*net.TCPListener` for TCP, and `heldListener` embeds one, so both satisfy it.
- **Rewritten subtest.** It still covers the failed exec, the kept identity and the lock state.
  Without the handover, its bind of the port at the exec would succeed and fail the test; this was read, not run.
  F2 and F3 are what it lost.
  The comments on `newHeldPorts` still fit the dev-mode subtest that uses it.
- **Scope and docs.** Every change traces to the goal.
  `docs/hub-view.md` and `doc.go` describe only a server that replaces itself, which Windows never does.

## Rejected

- A child started between the dup and the exec inherits the socket (`lens:code-correctness`): the window is a few calls long and the code comment names it.
  After a successful exec the new server holds the socket anyway, so the port is lost only if the server also ends while that child still runs.
  The proposed fix holds `syscall.ForkLock` across `beforeExec`, and a caller that neither execs nor reports a failure, as the subtest's stand-in does, would then block every later process start.
