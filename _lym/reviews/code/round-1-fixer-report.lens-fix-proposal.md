```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals (F1 to F4) that were fixed as proposed.

1. **MEDIUM** — F4, `internal/reedengine/serverlock.go`, `acquireServerLock` doc: "Every teardown that may end the server holds it from its session check through the kill-server that check decides, so no boot lands between them."
   - **Summary:** the universal claim is false, because at least one teardown ends the hub server without this lock.
   - **Evidence:** `StopServer` (`internal/reedengine/stopserver.go`) runs `kill-server` on `ServerName(hubPath)`, the same hub server, with no lock and no session check. It is reached from `internal/loomcli/hardenwiring.go:231`. The review's own `## Rejected` section calls this "by design".
   - **Change:** limit the sentence to teardowns that end the server only when no session is left, without naming the holders.

2. **LOW** — F3, `internal/reedengine/overlay.go`, `EndSessionByName` doc: "An absent session returns (false, nil) and kills nothing."
   - **Summary:** the sibling subtest still carries the wording the proposal removed as false.
   - **Evidence:** `internal/reedengine/endsession_integration_test.go:65` is `t.Run("AbsentSessionTouchesNothing", ...)`. It asserts only the kill counts and the remaining sessions, and an absent session does create the lock directory and file.

F1 and F2: no findings. Releasing before the pane wait follows the same order as `Down`, and the `summary.md` span matches the code.

Throwaway repositories created: none.

Tool calls:
- One Bash call: read `stopserver.go`, searched for `kill-server` and `StopServer` callers, and read the absent-session subtest. My context held none of these, only search hits and the review's mention of `StopServer`.
