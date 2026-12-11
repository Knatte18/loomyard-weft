```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Function and branch list**

1. `acquireServerLock`, `MkdirAll` fails (for example `LogsDir` under a read-only parent): returns a wrapped `create %s` error and takes no lock. Correct.
2. `acquireServerLock`, flock fails: returns `acquire reed server lock: …`. Correct.
3. `acquireServerLock`, standalone geometry (`LogsDir = &lt;stateDir&gt;/logs`): one lock per `stateDir`, the same scope as the socket key (`lym-&lt;hash8&gt;`). Correct.
4. `acquireServerLock`, hub geometry (`&lt;bolt&gt;/.lym/logs/reed-server.lock`): `refuseTrackedTree` clears `inBolt` at the `.lym` segment, so the lock is accepted. `pruneServerLogsLocked` only removes `tmux-*` names and `planSweep` only removes trace-pattern names, so neither deletes the lock file. Correct.
5. `ensureServerAndSessionLocked`, the session is already up and usable: the lock is held for the substrate check, then released by the defer. Correct.
6. `ensureServerAndSessionLocked`, the session is absent and `reviveDueLocked` is true: `errReviveFirst` returns, the defer releases the lock, and only then does `withRevivalFirst` call `reviveEarlierWorktrees` (revive.go:41-45). No nested acquisition. Correct.
7. `ensureServerAndSessionLocked`, area hub with no server answering: `BootArea` → `bootThroughSupervisor` makes a socket RPC to the supervisor (areaboot.go:235-253) and takes no reed lock in this process. Correct.
8. `ensureServerAndSessionLocked`, stale-holder reap, zombie reap and `guardBootSessionLocked` → `endServerWithoutReedSessionLocked`: all run under the boot's lock now. Correct for ordering.
9. `ensureServerAndSessionLocked`, the spawn fails (absent tmux binary, `CheckTmuxFloor`): the error returns and the defer releases the lock. Correct.
10. `Down`, `acquireServerLock` fails: returns before `kill-session`. Session, state and launch scripts are untouched and the error is reported. Consistent, and correct for an operational error.
11. `Down`, `serverPID` read before a long lock wait while a sibling boots a fresh server: the listing comes back non-empty, so the stale pid is never spent. If the server is already gone (`serverPID = 0`): `waitProcessExit(0)` returns at once and the socket scan decides. Correct.
12. `endSessionAndEmptyServerLocked`, `kill-session` errors: logged at Debug, and the function continues. Correct.
13. `endSessionAndEmptyServerLocked`, the listing returns `"sibling\n"` with no error: returns `(false, nil)`. Correct.
14. `endSessionAndEmptyServerLocked`, the listing returns `""` with no error: writes the stop, runs `kill-server` and `ensureGone`, and returns `(true, nil)`. Correct.
15. `endSessionAndEmptyServerLocked`, the listing fails with `no server running on …` (IsNoServer): the teardown branch runs. Correct.
16. `endSessionAndEmptyServerLocked`, the listing fails with `exit status 1: server exited unexpectedly` right after this Down killed the last session: returns `(false, nil)`. **Wrong**, see F1.
17. `endSessionAndEmptyServerLocked`, Windows/psmux with no server behind the socket: the error text does not match the tmux-specific `IsNoServer`. **Wrong**, see F2.
18. `endSessionAndEmptyServerLocked`, `ensureGone` fails: returns `(true, err)`. `Down` still reaps panes, then returns the error. Correct.
19. Named result `err` shadowing in `endSessionAndEmptyServerLocked`: every return passes explicit values, so the shadowing has no effect. Correct.

**Findings**

- **F1 — MEDIUM, design.** `internal/reedengine/serverlock.go:57`
  - Down's own last-session kill can make its listing fail with `server exited unexpectedly`. That is not a no-server error, so Down leaves the "up" server alone: it writes no discover stop, does not wait for the server to go, removes no socket file, and reports `EndedServer=false`.
  - Why this happens: reed never sets `exit-empty` (grep finds no hit in `internal/reedengine`), so tmux exits by itself once its last session is killed. probe.go:118-119 documents that a client connecting while the server exits fails with `server exited unexpectedly`. That string is not matched by `IsNoServer` (overlay.go:204-213).
  - The cleanup that used to run on this race now never runs. `EndedServer` is wrong for its consumer at `internal/reedcli/up.go:143`. The watchdog still exits on its idle counter (watchdog.go:186-195), so the missing stop costs speed, not correctness there.
  - The `ListingFails` row at lifecycleplan_test.go:59 pins this behaviour with `lost server`, an older tmux wording of the same server-went-away exit.
  - Evidence: serverlock.go:56-60, probe.go:118-119, overlay.go:204-213.
- **F2 — MEDIUM, design.** `internal/reedengine/serverlock.go:57`
  - On Windows, a no-server listing is never recognised. `IsNoServer` matches only tmux's Unix stderr texts. The repository records that tmux CLI probes on Windows exit identically with or without a server, so a no-server error cannot be told apart from a transient one there (watchdog.go:192-193, citing `proctree_windows.go`).
  - Down on Windows now takes the teardown branch only on an exit-0 empty listing. On any listing error it no longer reaps a leftover psmux `__warm__` holder or writes the stop. The boot's stale-holder reap at lifecycle.go:426-439 still recovers on the next boot.
  - Evidence: overlay.go:204-213, watchdog.go:188-193, lifecycle.go:427-428.

Outside my lens, one sentence: `endServerWithoutReedSessionLocked` (tmuxconf.go:142) still ends the server on any listing error, and it now does so while holding the boot's server lock. The summary names it as out of scope.

No throwaway repositories were created.

Tool calls:
1. `internal/hubgeom/areaboot.go` `bootThroughSupervisor`, and overlay.go `TmuxCmd.run`/`output`/`wrapTmuxError`: whether `BootArea` takes a reed lock, and the shape of listing errors. My context had neither.
2. overlay.go `retryExecAgain`: whether a `server exited` failure is retried before `IsNoServer` sees it. My context did not have it; it retries only EAGAIN.
