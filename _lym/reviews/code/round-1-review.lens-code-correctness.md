```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the diff's changed functions, branches and error paths.

**List (function or branch, case run, result)**
- `farmcore.KeptOff`, `Admit`: nil list, `all`, empty row, serving off with a kept row. Correct.
- `farmcore.DecideRoute`: no peers, one failed plus one up, brief and old refusal, expected. Correct for its facts, but a `Failed` mark overrides a brief refusal or a redial (finding 3).
- `farmcore.PickMachine`, `movesTo`: no peers, zero finishes, 100/91/90, waited-on peer gone from the candidates, farm-first. Correct.
- `gateslot.ChooseMachine`, `Record`: no farms, barred, two hosts. Correct, except with a host that has no history (finding 6).
- `farmserve.admit`, `requestLease`, `queueLease`, `answerLease`, `queueReport`: row kept off before and during a queue. Correct.
- `farmserve.beginProvision`: row kept off at connect, then lifted or re-paired. **Wrong** (finding 1).
- `placeTier`:
  - first wait, fail, here, cancelled, move, grant beating a move: correct.
  - failed request: wrong (finding 3).
  - draining listener: wrong (finding 5).
- `awaitPeers`: ctx end, bound passed, no wait needed. Correct.
- `decideRoute`, `readFarms`, `farmNamed`, `candidateFarms`, `farmsCause`, `farmPinned`: single, empty, kept peer redialing. Correct.
- `peerThrottle`, `startWait`: first and second peer. The wait is correct, but the granted run is wrong (finding 4).
- `weighMachines`: unreadable pool before waiting is correct. While waiting it blocks a move between peers (finding 9).
- `failPlacement`, `keptOffEntry`: single entry correct, row plus `all` wrong (finding 8).
- `placeRun`/`runFarm` after a farm grant of a kept-off row: **wrong** (finding 2).
- `listenerLeaser.Farm` refusal branch, `newFarmPairing`, `hubFarmPairing`, `moveLine`: correct.
- `SetKeptOff`, `policyOf`, `runKeepOff`: add, repeat, remove, remove absent, write failure. Correct.
- `keptOffStays`, `localBeamsOf`: `gate.farm.ssh`-only hub and the root's own setting wrong (finding 7).
- `shellguard` pattern: `keep-off all`, `--remove`. Correct.

**Findings**

1. **BLOCKING, design**, `internal/farmserve/connection.go` `beginProvision`. A keep-off refusal sticks to the connection after its cause is gone.
   - Case: the farm connects while `go` is kept off. `finishProvision(refusal)` sets `c.down`, and `provisionSeen` ignores any later Provision. The operator then runs `lym peer keep-off --remove go`.
   - Result: `queueReport` drops the refusal and shows free slots, so the sender reads the peer as up. `queueLease` starts from `cause := c.down`, so every lease is still refused with the old keep-off text until the connection ends. A kept-off row on the sender fails its run.
   - The row-unnamed refusal has the same fault. Its way forward is a fresh pairing, but `dialer.replace` closes the held connection only when the farm name differs.
   - Evidence: `connection.go` `beginProvision`, `finishProvision`, `queueLease`; `internal/farmserve/dial.go` `replace`; `internal/farmserve/peers.go:73-79`.
   - Fix: close the connection, or provision it, once the admission no longer refuses for the row.

2. **BLOCKING, design**, `internal/gatecli/farmroute.go:284-303` and `:442-466`. A kept-off row still runs on this machine once a farm lease was granted.
   - Case: `keptOff = "go"`, lease granted, and the attempt returns `fallback` (lost toolchain, unsendable dependency, withdrawn lease). `placeRun` records `local` and returns `done == false`, so the caller runs the tier here.
   - `rerunAfterFarm` (no verdict, shortage, crash, pressure stop), `runSkippedHere` and the budget re-run's `rerunOnLocalSlots` also take local slots without reading `e.keptOff`. D7 says such a run has "no fallback here".
   - Evidence: `farmroute.go:284-303`, `:451`, `:466`, `:492`; `farmattempt.go:538-711` (fallback returns).

3. **MEDIUM, design**, `internal/gatecli/farmchoice.go:201-218`. A failed request marks its peer failed for the whole run, even when the failure is a brief refusal or a redial.
   - One peer: `serve off` lands just before the request. `requestLease` rereads the policy and refuses at once, but the queue report follows the policy watch, which waits out `minPolicyRecheck` (1 s), or the recheck timer. `awaitPeers` still reads the peer as up on the same connection, so it marks the peer failed and a kept-off run halts. D7 says a short `serve off` "holds runs and fails none".
   - Two peers: A is redialing and B is up. The route is weigh, so nothing waits and A is marked failed. If B's request then fails, the run halts although A is expected or back up. The `placeTier` comment and the change description both say such a request is made again on the same peer.
   - Evidence: `farmchoice.go:205-215`; `route.go` `DecideRoute` (`!peer.Failed && …`); `connection.go:26-32`, `reportQueue`.

4. **MEDIUM, design**, `internal/gatecli/farmroute.go:273-284`. The first peer's throttle is applied to a run granted on another peer.
   - Case: septim is throttled and osl46 grants the lease. `placeRun` passes `throttle.on()` to `runFarm` whatever the peer, so the run on osl46 is sized by septim's throttle and its record says `throttled_until`.
   - The reverse also fails: `throttleOf` returns the first throttled machine among all the hub's paired ones. A throttle on osl46 alone is charged to septim, and osl46 runs unthrottled.
   - Evidence: `farmroute.go:273-284`; `farmthrottle.go:212-235`; `farmchoice.go:391-396`.

5. **MEDIUM, design**, `internal/gatecli/farmchoice.go` `decideRoute`, with `farmroute.go:87`. A draining listener halts a kept-off or `farm` run at once.
   - Case: the listener drains, for example after the live peers change. `Farm()` returns a plain error, so every peer counts as down and the route is fail. This also ends a run already waiting.
   - The peers are still connected, and a later call starts a new listener, so the halt is transient. Such a run used to fall back here.
   - Evidence: `farmroute.go:87-88`; `farmchoice.go:297-304`, `:227-233`; `farmlisten/state.go:180`.

6. **MEDIUM, design**, `internal/gateslot/chooser.go` `ChooseMachine`. A peer with no run history weighs as a zero run time against a peer with history.
   - Case: this machine has no recent run of the tier, which is normal for a kept-off row. Septim has 100 s of history and osl46 none. `Expected(osl46, local)` is 0, so osl46 finishes in 0 and beats septim by more than the margin, against `gate.farm.peers` order. The request also sends 0 expected seconds.
   - It returns whenever osl46 has had no run of the tier for a day.
   - Evidence: `chooser.go:403-417`, and the `runs[i] = history.Expected(farm.Host, p.Host, …)` loop. No test row covers it.

7. **MEDIUM, design**, `internal/peercli/list.go:94-149`. `keep_off_does_not_move` names the wrong set.
   - A hub with only `gate.farm.ssh` set and `gate.farm.peers` empty has a live peer through `ChoosePeer`, so keep-off does move its runs. `namesPeer` reads `hub.Peers` alone and lists the hub as staying.
   - The root's own `beam.gate_host: local` is never named, since `localBeams` in `hubgeom` skips the main worktree.
   - Evidence: `list.go:104-111`, `:129-149`; `farmcore/peers.go:146-155`; `hubgeom/dobbygeom.go` `localBeams` (`entry.Main`).

8. **LOW, design**, `internal/gatecli/farmpeer.go:74-78` and `internal/farmserve/peers.go:80-84`. With both `go` and `all` kept off, each way forward names one entry. The sender says to remove `go` and the server says to remove `all`. Either leaves the row kept off by the other.

9. **LOW, design**, `internal/gatecli/farmchoice.go:415-419`. While a run waits and this machine's pool cannot be read, `weighMachines` returns no choice. A kept-off run then stays on a peer that began refusing though another peer is up, and this machine's pool is no candidate for it anyway.

10. **LOW, design**, `internal/gatecli/run.go` (the `ensureFarmListener` failure line). It prints "so the tiers run on this machine". For a kept-off row or a `farm` host the tiers now halt with "no farm listener is running".

**Tool calls**
- One search across `farmserve`, `farmcore`, `gateslot`, `gatecli`, `langtable` and `hubgeom`. It read the policy recheck constants, `RunHistory.Expected`, `throttleOf`, the language table's names, `localBeams`, the farm attempt's fallback returns and `runListed`. My context held the callers of these but not their bodies.

No throwaway repository was created.
