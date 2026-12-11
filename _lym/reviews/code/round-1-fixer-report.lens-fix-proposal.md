```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F1 and F2), lens fix-proposal.

**[MEDIUM] F1: a failed process query on Windows now reads as "no process on the socket", so Down can kill a live shared server**
- Changed text: `internal/reedengine/serverlock.go`, the new branch `if pids := scanSocket(); len(pids) &gt; 0 { … leave up … }`, which otherwise falls through to `kill-server`.
- The proposal treats an empty scan as proof that the socket is free. On Windows, `serverProcessesOnSocket` also returns nil when the query itself fails. `proctree_windows.go:77` says "Returns nil on query failure; callers degrade to best-effort behavior", and lines 88-90 do `if err != nil { return nil }`.
- Concrete case: the session listing fails transiently on a Windows hub whose server still hosts a sibling's session, and the PowerShell `Get-CimInstance` call fails in the same Down (shell missing, CIM service busy, or the probe times out under load). Before the fix, Down left the server up. Now it writes the discover stop, runs `kill-server` and `ensureServerGoneLocked`, and ends the sibling's session. That is the outcome the server lock and this branch exist to prevent.
- On Linux the same nil comes from a failed `os.ReadDir("/proc")` (`proctree_linux.go`, `return nil` on read failure). That is far less likely, but the assumption is the same.
- The scan cannot tell "no process" from "could not look", and the proposal did not account for that. A sound change has the scan report a failed query separately and leaves the server up on a failed query, as before.

F2: no case found where the proposal is wrong. A told tmux runs `new-session` inside the same `spawnSession` closure, under the same deferred `serverLock.Release()`, so the test pins the span the production spawn shares.

No throwaway repositories created. No further tool calls made.
