```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff changes step by step with concrete inputs.

**Per function or branch: the case I ran, and whether the result is correct**

- `ensureThroughArea`: forwarding read fails (permission error). It returns `"", err` unwrapped before anything else runs. **Correct.** It matches the old `startCreelForAreaRelay`, which also returned the unwrapped error.
- `ensureThroughArea`: no button on (empty map). It skips `startCreel`. With status configured and not live, it returns `OutcomeForwardingOff`. With status not configured, it returns `OutcomeNotConfigured` first, the same order as before. **Correct.**
- `ensureThroughArea`: button on, `startCreel` returns an error. It returns `"", "slack: start the hub's creel daemon for the relay outside the area: %w"`. The supervisor is neither asked for status nor for a start, and no state is written. **Correct.** The wrap message is unchanged.
- `ensureThroughArea`: button on, daemon starts, status reports `Live`. The daemon start runs, then it returns `OutcomeLive`. **Correct**, and it matches the old slackcli order, which started the daemon before `EnsureRelay` whatever the status.
- `ensureThroughArea`: button on, daemon starts, status not live. It asks the supervisor for `start` and returns `OutcomeStarted`. **Correct.**
- `ensureThroughArea` with `whileAway`: button on, presence terminal. The daemon start runs, then it returns `OutcomeTerminal`. The result is correct, but see finding 1.
- `ensureThroughArea` with `startCreel` nil: it would panic. No production path reaches it nil. Only `EnsureRelay` and `EnsureRelayWhileAway` call `ensure` on `productionStarter`, and both set the seam. `StopRelay` and `SpawnRelayFromIntermediate` never reach `ensure`, and the only test that sets `inside` (`StarterWithArea`) requires the argument. **Correct.**
- `ensure` outside an area: `startCreel` is never called. **Correct.**
- `EnsureRelay` and `EnsureRelayWhileAway`: each copies the starter value, sets `startCreel` and calls `ensure` with `whileAway` false or true. **Correct.**
- `slackcli` `c.ensure`: same location, same closure. The inside check moved from `processInsideArea` to `slackengine.insideArea`. Both call `areaengine.HostProc().Self()` with the same wrap (`internal/slackcli/wiring.go:75`, `internal/slackengine/arearelay.go:163`). **Correct.**
- `orchcli` `relayStarter`: `StartHubDaemon(location)` and geometry both come from `location.HubPath`. Same hub. **Correct.**
- `fabriccli` `StartRelay`: `StartHubDaemon(acting)` and geometry both come from `acting.HubPath`. Same hub. **Correct.**
- `beamcli` `ensureSlackRelay`: `StartHubDaemon(prime)` and geometry both come from `prime.HubPath`. Same hub. **Correct.**

**Findings**

1. **LOW · design** · `internal/slackengine/start.go:319-323` (`ensureThroughArea`)
   - **What happens:** on the prime dobby's tick inside an area, with some button on but presence terminal, `EnsureRelayWhileAway` now dials, and if need be spawns, the creel daemon on every tick, though no relay is asked for.
   - **Failure path:** a failing daemon start turns that tick's `ensureSlackRelay` into an error every tick. Before, the tick returned `OutcomeTerminal` with no error.
   - **Effect:** the dobby loop does not stop. A tick error is logged and the loop goes on (`internal/dobbyengine/loop.go:734-739`; the tick joins the error at `internal/beamcli/dobbydeps.go:631`). The outcome is a tick-failure log and a socket dial per tick while the operator is at the terminal.
   - **Fix:** under `whileAway`, start the daemon only once the presence gate passes. Or accept the behaviour: the doc comment says "whatever the status" on purpose, and `slack start` and `slack away` behaved the same way before.

No other correctness defect found.

Tool calls (none created a throwaway repository):
1. `dobbydeps.go` 615–640, `slackengine` `insideArea` and `slackcli` `processInsideArea`: to see how the tick consumes `ensureSlackRelay`'s error and whether the two inside-area checks match. My context held neither.
2. `dobbyengine/loop.go`, where `deps.Tick` is called: to see whether a tick error stops the loop.
3. `dobbyengine/loop.go` 880–906 and the tick-error handling at line 734: to confirm a tick error is logged and the loop goes on.
