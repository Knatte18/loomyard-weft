```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the functions, branches and error paths the diff adds or changes, traced by reading. No code was run.

**List: case run, result**

1. `InheritListener`, parsing
   - `""`, `"-1"`, `"x"` and `"2147483648"` all fail in `ParseUint(…, 10, 31)` and return a wrapped error. No descriptor is touched. Correct.
   - `"2147483647"` that is not open: `NewFile` is non-nil, and `FileListener` fails on the dup. The error is returned and the file is closed. Correct.
2. `InheritListener`, listening TCP socket: `FileListener` dups it close-on-exec and non-blocking, and the original is closed by the defer. Correct.
3. `InheritListener`, listening unix socket: refused by the TCP check, and both descriptors are closed. Correct.
4. `InheritListener`, a live but wrong TCP socket (another port, or a stale descriptor): accepted with no check. **Not correct**, finding 1.
5. `keepAcrossExec` (Unix)
   - Live listener: the dup has close-on-exec unset. Correct.
   - Closed listener: `Control` errors and the error is returned. Correct.
   - Dup failure such as EMFILE: `dupErr` is returned and nothing is left open. Correct.
   - `SyscallConn` failure: returned. Correct.
6. `keepAcrossExec` (Windows): returns `ErrUnsupported`, and the caller logs it and closes the listener as before. Correct.
7. `beforeExec`
   - Success: the dup comes before `listener.Close`, so the port stays bound. Correct.
   - `keepAcrossExec` failure: logged, `closeKept` stays a no-op, `ListenerEnv` stays unset, and the new process relistens. Correct.
   - `Setenv(ListenerEnv)` failure: **not correct**, finding 2.
   - A child forked by a request in flight between the dup and the exec: **not correct**, finding 3.
8. `execFailed`: after a dup it closes the descriptor once, and without one it calls the no-op. `beforeExec` and `execFailed` run on the watch goroutine, so there is no race on `closeKept`. Correct.
9. `listenForMode`
   - `Inherited` nil: same as before, and a `listenLoopback` error is returned. Correct.
   - `Inherited` set, plain mode: `starting.Port` is the socket's port, which equals `previous.Port` in a direct handover. Correct.
   - `Inherited` set, dev mode: `Port` is kept, `DevPort` is the socket's port, and `DevPorts` gains no duplicate. Correct, since the re-exec keeps `os.Args` and so the mode.
10. `Run`, early returns with `Inherited` set (`ErrRunning`, state read error, token error): the listener is not closed, but the only production caller, `runServe`, then returns and the process exits. No finding.
11. `serveOptions`
    - Variable unset: nil interface, so the server opens its port. Correct.
    - Variable malformed: `InheritListener` returns a literal nil interface, a warning is logged, and the server opens its port. Correct.
    - Both variables are unset on every path. Correct.

**Findings**

1. LOW, `design`, `internal/hubview/run.go`, `listenForMode` (with `internal/hubview/handover.go`, `InheritListener`)
   - Summary: an inherited socket is served on without checking that it is on the port the state record names.
   - Case:
     - A server on port P is replaced by an older binary, which neither reads nor unsets `LYM_VIEW_LISTENER`.
     - That binary keeps the open descriptor and the variable, finds P bound, and moves to P2.
     - When it is later replaced by a binary with this change, `serveOptions` takes over the old descriptor and serves on P.
     - The record and the open pages say P2, so those pages lose their server although P2 was free to reopen.
   - Evidence: `run.go` `listener := opts.Inherited` followed by `port := listener.Addr()…` with no comparison to `wanted`; `handover.go` checks only for `*net.TCPAddr`.
   - Fix: use the inherited listener only when its port equals `wanted`; otherwise close it and call `listenLoopback`.

2. NIT, `design`, `internal/hubview/run.go`, `beforeExec`
   - Summary: when `Setenv(ListenerEnv)` fails, the kept descriptor stays open unnamed.
   - Case: the replacement inherits a listening socket it does not know of, cannot bind the port and moves to another one. Closing the descriptor would let it reopen the port. `os.Setenv` does not fail for this name in practice, hence NIT.
   - Evidence: the `else` branch in `beforeExec` logs the error only.
   - Fix: call `closeDescriptor` in that branch.

3. LOW, `design`, `internal/hubview/run.go`, `beforeExec`
   - Summary: a child started by another goroutine between the dup and the exec inherits the listening socket.
   - Case:
     - `lifecycle.check` holds back actions only, so a panel request in flight may still start a child. That a panel read starts one is inferred from `docs/hub-view.md` ("The report asks origin for archive tags, may fetch"); I did not trace the call.
     - If the child outlives the server, or the exec fails, the port stays bound until the child exits, and the next server falls back to another port.
     - The window spans `Setenv`, `listener.Close`, `httpServer.Close`, `releaseLock` and the exec, so it is short.
   - Evidence: the comment above `keepAcrossExec` in `run.go` admits the inheritance; `handover_unix.go` calls `syscall.Dup` with no `syscall.ForkLock`.
   - Fix: hold `syscall.ForkLock.RLock` from the dup until the exec, and release it in `execFailed`. `syscall.Exec` does not take that lock.

Tool calls: none. Throwaway repositories created: none.
