```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the F1, F3 and F4 fixes.

**LOW**: `internal/reedengine/serverlock.go`, the `acquireServerLock` doc: "Every teardown that may end the server holds it from its session check through the kill-server that check decides".
- **Problem:** the universal claim does not hold for every path that ends the server.
- **Evidence:** `StopServer` in `internal/reedengine/stopserver.go` runs `kill-server` without taking the server lock and without a session check. The review's Rejected section says that is by design.
- **Possible change:** narrow the sentence to teardowns that end the server only when no session is left.

No other findings. I traced these paths:
- **`ReapSession`:** a zero timeout still becomes `reapExitTimeout`. A failed pane listing still reaches `kill-session`, and the kill error is returned after the pane wait.
- **`endSessionByNameVia`:**
  - A failed lock acquire returns before any tmux call.
  - A `has-session` error or an absent session releases the lock and returns `false` with the error or `nil`.
  - A failed `kill-session` still runs the listing rule, releases the lock, waits on the panes and returns `true, killErr`.
  - Failures of `kill-server` and socket-file removal are logged at Debug and still reach the release.
- **Order change:** the listing and socket scan now run while pane processes may still be alive, as in `Down`. A pane process that matched the scan could only leave the server up, and only after a failed listing.
- **Callers:** the earlier search of `internal` and `docs` showed no use of the removed `reapSessionVia` outside `overlay.go`.
- **Tests:** the fix added none, so there was no new test to check against the defect.

Tool calls:
1. One Bash call read `stopserver.go`, which my context lacked, to test the "every teardown" claim. The same call ran `git diff --stat` for the list of changed files, which my context also lacked.

I created no throwaway repositories.
