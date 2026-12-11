```yaml
lens: fix-code-correctness
outcome: reported
```

fix-code-correctness lens: I checked the correctness of the code the F1 and F2 fixes changed.

**F1 branch in `endSessionAndEmptyServerLocked`.** I ran these cases through it step by step:
- **"server exited unexpectedly" with nothing on the socket:** `IsNoServer` is false. The scan returns none, so it logs at Debug and falls through. `err != nil` skips the non-empty check, and the teardown runs: discover stop, kill-server, `ensureGone`, then `true`. This is correct.
- **Failed listing with pid 5151 on the socket:** it logs a Warn and returns `(false, nil)`. This is correct.
- **No-server error:** `IsNoServer` short-circuits before the scan, so behaviour is unchanged.
- **Production `ensureGone` in the new row:** the serverPID read is 0, and `waitProcessExit(0)` returns nil at once (`lifecycle.go:1160`). The real scan on the test socket finds nothing, so the row takes the same path `NoServerAnswersTheListing` already takes.
- **Callers:** Down at `lifecycle.go:916` and `reedcli/up.go:143` still hold. Only the conditions behind `EndedServer=true` widened, and both treat `true` as "wait on the server's exit".

**F2 test.** On the told path, `spawnSession` sends new-session through the fake (`lifecycle.go:488-495`). The `%w` wrap keeps `errors.Is(err, spawnRefused)` true. The fixer's red-check showed new-session unlocked once the lock was released early.

Both tests fail with the defect in place, as the parent's red-check gate runs showed (`ListingFailsWithAProcessOnTheSocket` and `ServerExitsDuringTheListing` each failed under the opposite break).

Findings:

1. **LOW** (`internal/reedengine/serverlock.go`, the new `if pids := scanSocket(); len(pids) &gt; 0` branch). A failed listing whose process scan also fails now ends a server that may host live sibling sessions. Before the fix, every non-no-server listing failure left the server up.
   - Evidence: `serverProcessesOnSocket` returns nil on a failed query. On Linux that is a `/proc` ReadDir failure (`proctree_linux.go:111-113`). On Windows it is a failed PowerShell/CIM query (`proctree_windows.go:87-90`), with the comment "callers degrade to best-effort behavior".
   - The new branch reads nil as "no process holds the socket" and runs kill-server.
   - Both calls have to fail together, so the window is narrow. A scan that cannot answer could still keep the server up, which is the old behaviour, instead of counting as an empty socket. That would need the scan to report its own failure apart from "none found".

2. **LOW** (same branch). A failed listing whose server is still exiting when the scan runs is left up with the Warn and `EndedServer=false`. So the F1 race is narrowed, not closed.
   - Evidence: the listing gets "server exited unexpectedly" from a server in its exit path, then the scan runs right after. On Linux, a zombie's cmdline reads empty, so it does not match. But a server still running its exit path matches, and on Windows the PowerShell spawn delay makes this less likely.
   - The outcome is the pre-fix behaviour, with no new harm. I note it only because the fix's doc comment claims the process table decides the race.

Further tool calls:
- grep of `IsNoServer` (`overlay.go`) and `waitProcessExit` (`lifecycle.go`): my context did not show the exact text `IsNoServer` matches, or how `waitProcessExit` handles pid 0 on the new row's teardown path.

I created no throwaway repository.
