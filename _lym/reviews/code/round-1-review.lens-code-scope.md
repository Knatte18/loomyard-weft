```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the goal points of the decision record (lens code-scope).

**Goal points** (the record has no `Added after Discussion` entries)
- G1: the port stays bound while the server replaces itself, so no other process takes it and open pages keep working.
- G2: leave the listening socket open across the exec and name its descriptor in an environment variable beside `LYM_VIEW_REEXEC`.
- G3: Windows replaces no process this way and keeps today's path.
- G4: the port check of `TestViewHalts_HeaderSwitchesAndInboxActionsAct` no longer depends on the gap.

**Per change**
1. `internal/hubview/handover_unix.go`, and `beforeExec` in `run.go` (duplicate the descriptor, set `ListenerEnv`): G1, G2.
2. `closeKept` in `execFailed` (`run.go`): forced by change 1, since a failed exec would otherwise leave the duplicate open.
3. `internal/hubview/handover.go` (`ListenerEnv`, `InheritListener`): G2. The TCP check guards the later `*net.TCPAddr` assertion in `listenForMode`, so it is forced.
4. `Options.Inherited` and the `listenForMode` branch (`run.go`): G1, G2.
5. The `Options.Listen` comment, which now asks for `syscall.Conn`: forced by change 1.
6. `serveOptions` in `internal/viewcli/cli.go` (take the socket over, unset the variable, log a failure): G2. The fallback to opening the port again is today's path.
7. `internal/hubview/handover_windows.go`: G3.
8. `docs/hub-view.md` and `internal/hubview/doc.go`: forced by changes 1 to 4, which they describe.
9. The rewritten re-exec subtest in `run_test.go`: forced by changes 1 to 4. The failed-exec half keeps the old case's subject, and the fresh clock is forced by the first server's leftover timer.

**Per decision**
- G1: changes 1, 3, 4, 6.
- G2: changes 1, 3, 4, 6.
- G3: change 7. On Windows `keepAcrossExec` returns an error, and the fallback closes and reopens the port as before.
- G4: changes 1, 3, 4, 6, with no edit to the test. `sameServer` in `internal/viewcli/header_linux_integration_test.go:138-145` checks the port after a real exec of the built binary, which now goes through the handover.

No change is without a decision, and no decision is without a change. The range holds one commit with no `Pattern-Departure:` trailer, and none is needed.

**Findings:** none.

**Outside my lens, for the handler:** `sessionEnvNames` in `internal/hubview/actions.go:57-67` lists `ReexecEnv` but not the new `ListenerEnv`. The affected-set lens owns whether that matters, given that `serveOptions` unsets the variable.

**Tool calls:** none. **Throwaway repositories:** none.
