```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes against concrete inputs.

**Function and branch list**

- `listenerLeaser.Farm` (`internal/gatecli/farmroute.go`):
  - No farm, `Lost` 1 s ago: wraps `errFarmRedialing`. Correct.
  - No farm, `Lost` nil: "no farm is connected". Correct.
  - Draining with `Lost` set: the drain cause wins. Correct.
  - Listener dead with a stale `Lost`: "no farm listener is running". Correct.
  - Farm held with `Threads` 0: view threads 0. Correct.
- `State.Redialing` (`internal/farmlisten/state.go`):
  - `Lost` nil, or a farm held: false. Correct.
  - Exactly `At` + `RedialGrace`: false. Correct.
  - Wall clock stepped back after the loss: stays true past the grace. Not correct, finding 3.
- `hub.drop` / `hub.hold` (`internal/farmlisten/accept.go`):
  - `drop` writes the record before it closes `lost`, under `mu`, so a relay woken by `lost` reads the farm as lost. Correct.
  - `hold` clears `Lost`, and a refused second farm leaves it alone. Correct.
  - `drop`'s only caller is `accept.go:131`. Correct.
- `greet`: a Hello from an older farm without `threads` decodes to 0. Correct.
- `farmAfterRedial` (`internal/gatecli/farmchoice.go`):
  - Not redialing: returns `waited` false with the leaser's own error. Correct.
  - Redialing, then back: returns `waited` true and the new view. Correct.
  - Farm never comes back: the grace passes and the call returns "no farm is connected", so it falls back. Correct.
  - Context cancelled mid-wait: returns `ctx.Err()`. Correct.
  - A second gate call that starts mid-wait does its own independent read loop and shares no state. Correct.
- `placeTier` start:
  - Call cancelled during the wait: code 1. Correct.
  - Wait ended with a listener error: that cause. Correct.
- `placeTier` failed farm grant:
  - Redialing, then back: the wait record is removed, `current` is nil and the machines are weighed again. Correct.
  - Redialing past the grace: the original lease error is the cause. Correct.
  - `FarmRefusal` from a connected farm: not redialing, so it falls back with no loop. Correct.
  - Farm already back when the state is re-read: falls back locally. Not correct, finding 2.
- `placeTier` ticker branch:
  - Read error while redialing: `view` and `farmUp` are kept. That matches the doc.
  - A local wait can still be moved to a farm that is not connected. Finding 5.
- `placed`:
  - Local grant: `farmThreads` is filled but unused. Harmless.
  - Farm grant: `view.threads`. Correct.
- `farmTierRun` (`internal/gatecli/farmattempt.go`):
  - Nil map with threads 16: parallel 16, and `GOMAXPROCS` is replaced only when the tier sets it. Correct.
  - Threads 0 with no entry: the run is unchanged. Correct.
  - `maps.Clone` leaves the caller's env untouched. Correct.
  - The farm tier reaches `tierCommandEnv`, `gateSetEnvNames`, `renderTierCommand` and `PrebuildParallel`. Correct.
  - The local rerun gets the unchanged `run`. Correct.
- `decodeFarmTierParallel` (`internal/gateslot/config.go`):
  - `16` and `"8"` load. Correct.
  - `0`, `-1`, `~`, a mapping value or `8.0` are refused. Correct.
  - Map absent: empty map. Correct.
  - An entry for an undeclared tier is accepted with no word. Finding 4.
- `DefaultTiming` silence raised to 1 m: it also sets the farm's dial timeout and the handshake bound. Finding 1.

**Findings**

1. **MEDIUM, design.** `internal/farmwire/heartbeat.go:27`: the raised silence bound also sets the farm's dial timeout and its handshake bound.
   - The farm server's TCP dial timeout is `DefaultTiming().Silence` (`internal/farmserve/serve.go:148`), and so is the handshake bound (`internal/farmwire/conn.go:111`).
   - `dialer.pass` dials candidates one after another (`internal/farmserve/dial.go` `pass`).
   - So one black-holed candidate ahead of the reachable one now holds a redial for up to 60 s, where it was 15 s.
   - That is past `farmlisten.RedialGrace` (30 s, `state.go`), so `farmAfterRedial` times out and the call falls back locally while the farm is still redialing. This defeats the new redial wait.
   - Evidence: `serve.go:148`, `conn.go:111`, `dial.go` `pass`.
2. **LOW, design.** `internal/gatecli/farmchoice.go`, the `waited && err == nil` retry in `placeTier`'s grant case: a farm that is already back when the failed grant is handled gets no retry.
   - `redialFloor` counts from the previous dial's start (`dial.go:21`, the `loop` that applies it).
   - So a farm whose connection lasted longer than a second redials at once, and `farmAfterRedial` can then read it connected with `waited` false.
   - The call then returns the lost-lease cause and runs locally with the farm up, which is the fallback this task removes.
   - Evidence: `farmchoice.go` grant case; `dial.go` `loop`.
3. **LOW, design.** `internal/farmlisten/state.go`, `Redialing` compares wall-clock `time.Now()` with the recorded `Lost.At`. The JSON record carries no monotonic reading.
   - If the clock steps backwards after a loss, `now.Sub(At)` stays below the grace.
   - `farmAfterRedial`'s loop then runs past the "waits up to 30s" its own line prints, ended only by cancellation.
   - Evidence: `state.go` `Redialing`; `farmchoice.go` `farmAfterRedial` loop.
4. **LOW, consistency.** `internal/gateslot/config.go`, `decodeFarmTierParallel`: an entry for a tier the hub does not declare, such as a typo like `tierl`, loads silently and has no effect.
   - `gate.tier_parallel` warns about and drops such an entry (`tiers.go` `applyTierParallel`, `undeclaredTierParallelWayForward`).
   - Evidence: `config.go` `decodeFarmTierParallel`; `tiers.go:344-371`.
5. **LOW, design.** `internal/gatecli/farmchoice.go`, `placeTier`'s ticker case: a run can give up its local wait for a farm that is not connected.
   - While the farm is redialing, the stale `view` with `farmUp` true can make the chooser pick the farm.
   - `endWait` then cancels the local wait, and the farm request fails at once in `newRelay` with "farmlisten: no farm is connected" (`internal/farmlisten/relay.go` `newRelay`).
   - The run then blocks in `farmAfterRedial` for up to 30 s holding no local wait, and loses its place in the local queue.
   - Evidence: `farmchoice.go` ticker case and loop head; `relay.go` `newRelay`.

**Tool calls**

1. Read `internal/gatecli/farmattempt.go:40-118` and grepped the `drop` callers and `redialFloor`. My context lacked `farmRunRequest`'s env build, to check that the farm tier reaches the command env, and where the listener drops a farm and how the farm's redial floor is measured.

I created no throwaway repository.
