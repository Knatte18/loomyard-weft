```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that the fix carried out as written.

**1. MEDIUM: F5, the spawn-on-free-lock in `handToServer` (`internal/viewcli/open.go`). It breaks an `open` that runs while a server re-execs after a binary update.**
- `beforeExec` (`run.go`) writes the record, closes the listener, then releases the lock. The new image re-acquires the lock and keeps the same token and port.
- Case: `open` finds the server live, its hand hits the closed listener (`errNoServer`), and `hubview.Live` then reads false in that window.
- It now sets `previousToken` to the current token and spawns a second `serve`.
  - If the re-exec'd image wins the lock, the spawned serve gets `ErrRunning`. `runningState` then skips the healthy server's token on every poll, so `open` refuses after 15 s.
  - If the spawned serve wins, it draws a new token and the re-exec'd image exits. Open pages get 401, although `docs/hub-view.md` says they go on refreshing across a replacement.
- Before the fix, an `open` that saw `live == true` had `previousToken == ""` and never spawned, so it reached the re-exec'd server on the next poll.
- The window is narrow.
- A possible change: after the first poll, spawn only when two consecutive polls find the lock free.

**2. MEDIUM: F3, returning `checkHandedHub`'s refusal unwrapped (`resolveWorkingHub`, `internal/viewcli/open.go`). From a plain git repository outside any hub, `open` now names a false cause and a wrong way forward.**
- `lymcwd.Resolve` succeeds in any git worktree and takes its parent directory as `HubPath` (`lymcwd.go`, `resolveCore`).
- `PrimeOfHub(parent)` then resolves one of the parent's git repositories, such as the cwd itself, so it succeeds too (`primeofhub.go`).
- `checkHandedHub` therefore fails at the shortname: "the hub /home/x/Code has no shortname in ...; way forward: record one with `lym fabric shortname <name>` from a worktree of the hub". `/home/x/Code` is not a hub.
- Before the fix, the same refusal was prefixed with "none resolves here" and ended "run it from a worktree of a hub", which was correct for this case.
- F3's aim, a clear refusal for a real hub with no shortname, holds. The unwrapped path needs to tell a real hub from a mere parent directory (for example, whether its `_bolt` exists), or keep "or run it from a worktree of a hub" as a second way forward.

I found no breaking case for F1, F2, F4, F6 and F8–F13. For F8, `hubs.html`'s only `hx` links are the filter links to the same layout, so ignoring titles leaves none stale.

Tool calls:
- One `Bash` call reading `internal/hubgeom/primeofhub.go`, `lymcwd.Resolve`/`resolveCore` and `templates/hubs.html`; my context held none of them.
