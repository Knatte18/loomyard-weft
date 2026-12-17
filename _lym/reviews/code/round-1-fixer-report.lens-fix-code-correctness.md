```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check that the code and tests changed by the F1–F3 fixes behave correctly.

No BLOCKING or MEDIUM findings. Two LOW:

1. **LOW**, `internal/sandboxhub/runner.go`, `Run` and `endedError`: a child that never started is reported as "was asked to end", and for a write row as "its write may have landed".
   - Input: a `board upsert` whose connection was accepted just before the daemon stopped, so `ctx` is already done when `child.Run()` is called.
   - `exec.CommandContext`'s `Start` then returns `ctx.Err()` without starting the process (Go stdlib behaviour, from memory), and the new `ctx.Err()` branch answers as if the child had run.
   - The advice to read before retrying is still safe, but the statement is false. `child.Process == nil` tells the two cases apart.
2. **LOW**, `internal/sandboxhub/runner.go`, the `ctx.Err()` branch: no test holds it. Removing the branch brings back F1's "re-run" answer on a landed write, and nothing fails. `selfexec.LymBinary` returns `ErrTestBinary` under `go test`, so testing it needs a seam that `Run` does not have.

What I checked and found sound:
- **Answer delivery on daemon stop:** `creelengine/server.go` closes the listener and `done`, then waits on the wait group. A broker connection is closed only after `serve` returns, so the new error reaches the tented caller.
- **Callers:** `sandboxcli.run` and `strandbroker.runSandbox` both pass the error through, so neither needs a change.
- **F3 assertion:** the pinned text comes from `verbStatus`, which runs only after `callerBy`, and the red check showed it failing on a caller refusal.
- **Pusher cleanup:** it is registered after the temp directory, so it runs before the directory is removed.

Outside this lens: the `shedrun.WriteSeed` setup in the drift-defer subtest no longer appears to affect the asserted refusal, since `openSlugWorktree` and `verbStatus` don't read the seed.

No throwaway repositories created.

Tool calls:
- grep of `creelengine` daemon stop paths and `openSlugWorktree`: neither was in context.
- Read of `internal/creelengine/server.go` lines 128–307: needed to see whether a stopping daemon still writes the broker's answer.
