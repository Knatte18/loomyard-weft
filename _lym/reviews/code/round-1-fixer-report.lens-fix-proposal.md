```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that were carried out (F1's core and F2).

- **LOW** | `runner.go#Run`, the `ctx.Err()` check and `endedError`: a child that never started is reported as "was asked to end" with "its write may have landed".
  - **Case:** the daemon's context ends after admission but before `child.Run()`. `exec.Cmd.Start` then returns `ctx.Err()` without starting a process, and the new check answers through `endedError`. For a write row the message claims a possible write that cannot have happened.
  - **Impact:** the error is on the safe side (the caller checks before retrying) and the window is narrow. `child.ProcessState == nil` tells this case apart.
  - **Evidence:** the never-started behaviour is from my knowledge of `os/exec`; I did not re-read the source. It also means the new log line "asked to end" can follow a child that never ran.

No other findings.
- **F1 delivery:** the check's error does reach a tented caller at daemon stop. `server.go` closes only the listener and then runs `srv.wg.Wait()`, so open connections still get their answer. The client does not resend after the request was written.
- **F2:** both lists now name `broker-sandbox`, and the sentences after them still hold for it.

Outside my scope: `brokercall.go` `afterAcceptWayForward` says of a sandbox row "the row's child runs on to its end". That is about a dropped connection and does not hold if the daemon stops. The fix did not touch it.

No throwaway repositories were created.

Calls:
1. `grep` of `internal/creelengine/daemon.go`: looking for the daemon's stop code, which my context lacked; the file does not exist.
2. `grep` across `internal/creelengine`: locating the stop and client retry code, not in context.
3. `sed -n` spans of `server.go` and `brokercall.go`: checking whether the error is delivered at stop and whether the client resends; neither file was in context.
