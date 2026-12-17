```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran a concrete case through each function and branch the diff adds or changes.

**Cases run**
- `Handler.Serve`, sandbox verb with no sandbox field: the host read is skipped, the request is refused under the request rule, and the log line handles the empty request. Correct.
- `Handler.Serve`, sandbox verb from an orchestrator: `sandboxCallerScope` refuses it before `ReadFacts`, so nothing of the target hub is read. Correct.
- `Handler.Serve`, an admitted row that exits 3: the answer carries status 3 and the log records 3. Correct.
- `sandboxCallerScope`:
  - a program sender is refused under the program rule;
  - a strand with a slug whose pane sits in the prime is refused under the caller rule;
  - a name that does not parse is refused under the caller rule.
  All correct.
- `decideSandbox`:
  - an empty sandbox field is refused;
  - a judge refusal is converted;
  - an admission becomes an action carrying the admission.
  All correct.
- `sandboxRefusal`:
  - judge text `sandbox: X; way forward: Y` splits into detail `sandbox: X` and way forward `Y`;
  - text with no way forward falls back to the `--help` way forward.
  Correct.
- `SandboxRequestOf` and `hubRequest`: no flags gives empty flags on both sides, and flags keep their order. Correct.
- `Client.Sandbox`: an answer with no sandbox result returns an error; an all-zero answer still decodes as present, because the JSON object is there. Correct.
- `runThroughBroker`: a failure at `ResolveWorktree`, `BrokerClient` or `Sandbox` each prints the JSON error envelope and returns its code. Correct.
- `printAnswer`: writes both outputs and returns the status. Correct.
- `servedOutcome`: a refusal gives its rule, another error gives the error, and success gives the status. A nil git answer with no error panics, but it did before this diff too. Correct.
- `afterAcceptWayForward`, sandbox verb: returns the row's read text. Correct.
- `creelengine.Run`: `srv.ctx` is set before `go srv.accept`, so every handler sees it, and the daemon is built only at `server.go:104`, so no nil context reaches `exec.CommandContext`. Correct.
- Daemon stop: every connection handler is in the wait group, so the cancelled context reaches `sandboxhub.Run`. Correct.
- `sandboxhub.Run` when the context ends while a child is running: **incorrect**, see finding 1.
- `BrokerClient` rename: no reference to the old name is left under `internal/`. Correct.

**Findings**

1. **MEDIUM**, class `design`, location `internal/sandboxhub/runner.go:110`. A sandbox child ended by a daemon stop gets a wrong outcome and a wrong way forward.
   - **What happens:** when the daemon's context ends, the runner sends SIGTERM through its cancel function.
     - If the child finishes its write and exits 0 within the grace period, `exec.Cmd.Wait` returns `context.Canceled`. Go's own `os/exec/exec.go` does this at lines 809 and 943: on a clean exit it takes the context's error. That is not an exit error, so `Run` returns "sandbox: run the row … : context canceled; way forward: re-run". The client is told to re-run a write that already landed, against D7's rule to check the row's read before a retry.
     - If SIGTERM kills the child, its exit code is -1. The answer carries status -1, which the CLI turns into exit code 255, and nothing says the daemon stopped.
   - **Evidence:**
     - `internal/sandboxhub/runner.go:110-120`: the cancel function and grace period are set, and anything that is not an exit error becomes "could not start … re-run".
     - `$GOROOT/src/os/exec/exec.go:809` and `:943`, Go 1.26.8.
   - **Fix:** when the context has ended, check for that first and answer an error naming the daemon's stop, with the row's-read way forward, whatever `Wait` returned. Never answer "re-run".

Tool call 1: I grepped where the creel daemon struct is built (to rule out a nil context reaching the broker), read `lymcwd.ResolveWorktree`, and read the context and `WaitDelay` handling in Go's `os/exec/exec.go`. My context held none of the three. I created no throwaway repository.
