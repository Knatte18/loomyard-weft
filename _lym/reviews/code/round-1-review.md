---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/reedengine/overlay.go#endSessionByNameVia
    summary: The hub-wide server lock is held across reapSessionVia's wait for the pane children, up to reapExitTimeout (15s), so every sibling worktree's session boot and Down on the hub stalls behind a gone worktree's pane reap. Down deliberately releases the lock before its own reapPaneChildren.
    fix: "In internal/reedengine/overlay.go, release the server lock before the pane-children wait. Split reapSessionVia into two steps: the pane listing, descendantClosurePIDs over sessionReapRoots, and reapSessionKill, returning (pids, killErr); then the reapPaneChildren(pids, timeout) wait. ReapSession keeps calling both steps back to back, so it is unchanged. In endSessionByNameVia, under the lock, run the first step, then noReedSessionLeftLocked, kill-server and removeSocketFileOnceGone. Release the lock explicitly instead of by defer, then call reapPaneChildren(pids, reapExitTimeout). Down's span in lifecycle.go (acquire, endSessionAndEmptyServerLocked, Release, then reapPaneChildren) is the model. Unverified: whether the fixer wants the socket-file wait (socketGoneWait, 2s) inside the lock too. Keep it inside, since a sibling boot's fresh server must not race the removal."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description's Design decisions bullet says the lock span is the same span Down holds it across, but Down holds it from kill-session through ensureServerGone and reaps pane children after release. endSessionByNameVia holds it from has-session through the pane-children wait and the socket-file wait."
    fix: "In _lym/landing/summary.md under ## Design decisions, replace the sentence claiming the same span as Down with the span the code holds once F1 is fixed: from has-session through kill-session, the listing, kill-server and the socket-file wait, with the pane-children wait after release, as Down does. If F1 is not fixed, state the span the code holds now, including the pane-children wait."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/overlay.go#EndSessionByName
    summary: The EndSessionByName doc still says an absent session touches nothing, but endSessionByNameVia now runs acquireServerLockIn first, which creates the hub logs directory and reed-server.lock before has-session.
    fix: "In the EndSessionByName doc comment in internal/reedengine/overlay.go, replace `An absent session returns (false, nil) and touches nothing.` with `An absent session returns (false, nil) and kills nothing.`. The server lock line above it already says the lock is taken."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/serverlock.go#acquireServerLock
    summary: The acquireServerLock doc lists only a session boot and Down as holders of the server lock and concludes only about Down's check. The diff adds EndSessionByName as a third holder of the same lock file.
    fix: "In the acquireServerLock doc comment in internal/reedengine/serverlock.go, replace the Down-specific lines (`Down holds it from killing its session through the server teardown.` and `No boot therefore lands between Down's check that no session is left and the kill-server that check decides.`) with a statement that every teardown that may end the server holds it from its session check through the kill-server that check decides, so no boot lands between them. Do not enumerate the holders."
---

### [MEDIUM] Server lock held across the pane-children reap wait

**Location:** `internal/reedengine/overlay.go#endSessionByNameVia`
**Issue:** `endSessionByNameVia` takes the lock with a deferred release, then calls `reapSessionVia(cmd, shellPath, socketKey, sessionName, 0)`.
That call runs `reapPaneChildren(pids, reapExitTimeout)`, with `reapExitTimeout = 15 * time.Second` (`lifecycle.go:1035`), and then `removeSocketFileOnceGone(..., socketGoneWait)` runs (2s).
Every boot of every sibling worktree takes the same lock at `lifecycle.go:385`, and Down takes it at `lifecycle.go:913`, so they block for that whole time.
Down holds the lock only across `endSessionAndEmptyServerLocked`, releases it, and only then runs `reapPaneChildren` (`lifecycle.go:913-926`).
The goal asks to apply the same lock, and the pane wait guards nothing a boot can race: the lock exists only to order the listing and kill-server against a boot.

### [LOW] Change description misstates the lock span

**Location:** `_lym/landing/summary.md`
**Issue:** The Design decisions bullet says the span "is the same span `Down` holds it across".
Down's span ends before its pane reap, and it opens at kill-session rather than at a has-session check.
`endSessionByNameVia` holds the lock through `reapSessionVia`'s pane-children wait.

### [LOW] EndSessionByName doc says an absent session touches nothing

**Location:** `internal/reedengine/overlay.go#EndSessionByName`
**Issue:** `acquireServerLockIn` (`serverlock.go:33-38`) runs `os.MkdirAll(dir)` and creates `reed-server.lock` before `hasSession` runs.
An absent session therefore still creates the lock file, which the doc's closing line says it does not.

### [LOW] acquireServerLock doc lists only two holders

**Location:** `internal/reedengine/serverlock.go#acquireServerLock`
**Issue:** The doc that defines the lock still names only a session boot and Down, and concludes only about Down's check.
`endSessionByNameVia` now holds the same lock file through `acquireServerLockIn`.
The package doc at `doc.go:46` was updated; this one was not.

## Rejected

- Lock file mismatch between pair teardown and session boots: `fabriclayout.HubLogsDir(t.prime.HubPath)` is the same expression `hubgeom.reedGeometry` uses for `LogsDir` (`hubgeom.go:136`), and both start from the hub's own `HubPath`, so pair teardown, boots and Down lock the same file. `ServerName(t.prime.HubPath)` already depends on that path agreeing.
- Deadlock: the gone-worktree branch of `endReedSession` builds no engine and holds no op lock, nothing inside the span takes the server lock again, and the server lock calls out to nothing that takes another lock.
- Throwaway `Engine` in `EndSessionByName`: Linux `socketProcesses` reads `cfg.Tmux` and `Socket()`, and Windows reads `cfg.Shell` too; all three are set. That the production wiring is untested is a missing single-case test, which the rubric says is no finding.
- Refused boot whose listing fails while its own server holds the socket: leaving the server up with a Warn is the rule the goal asks for.
- Other kill-server sites: `StopServer` stops a whole hub's server by path for hardenshed's reap, by design. `reapSocketProcesses` runs under the boot's lock against a sessionless holder. Neither is a session-teardown decision the goal names.
- Repeated failed-listing rows across the Down, endsession and tmuxconf tables: each caller broke before at its own wiring, and the rows are cheap tier-0 rows in tables that already exist, so they are not redundant tests.
