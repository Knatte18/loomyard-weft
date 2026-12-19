```yaml
lens: code-correctness
outcome: reported
```

I ran the code-correctness lens over each function and branch the diff adds or changes. It found 1 BLOCKING and 3 MEDIUM findings.

**Cases run:**
- **`farmcore.DecideRoute`, new `holds` rule.**
  - FarmFirst, Waited 0, no peers: `RouteHere`, correct.
  - FarmFirst, Waited 1m, one expected peer and one brief refusal: `RouteWait`, correct.
  - Waited exactly `FarmFirstWait`: `holds` is false, so `RouteHere`, correct at the boundary.
  - FarmFirst with one failed peer and one expected peer: `LocalCandidate` is true because there are no candidates, `holds` is true, so `RouteWait`, correct.
  - Not farm-first with a local candidate: behaviour unchanged, correct.
- **`listenerLeaser.Farm`, new BuildDown/Down case.**
  - BuildDown set at Hello, `Since` = now: brief refusal, so the run waits. Correct only for the first 30s.
  - Down set while the run's connection is already more than 30s old (deploy, or an update waiting for active runs): `RefusedPastGrace` is true at once. Incorrect, see F1.
  - ReleaseDown and Down both set: reads as up, as before. Unchanged.
  - Protocol mismatch with no Down: reads as up. Unchanged, not this diff's.
- **`awaitPeers` with `started` and `time.Since`.**
  - Cancelled context: returns `RouteWait` with `waited` true, and the caller checks ctx. Correct.
  - Wait past 2m: `RouteHere`, and `placeTier` returns `farmsCause`, a stated cause. Correct.
  - A bound across repeated calls is missing, see F3.
- **`placeTier`, ticker branch, `decideRoute(..., 0)`.** Case: a farm-first run whose farm wait is current while the listener starts draining. Incorrect, see F2.
- **`placeTier`, failed-grant branch.** Draining farm: `awaitPeers` waits for up to 2m and the loop weighs again. Correct for one drain; flapping repeats it without bound (F3).
- **`lostBriefly` / `pendingFarm` extraction.** Same predicate as before. Correct.
- **`startPendingListener` condition.** Checked operator precedence, `(!a && !b) || !c`. Correct. A failed start replaces each pending farm's error, so the next decision is `RouteHere` with the start's cause. Correct.
- **`peerFarms` asksForFarm with farm-first.** Case: peer machine off, SSH start stamped by this call. Each farm-first run waits for the start window. See F4.
- **`placed` switch.**
  - `grant.local` nil: no cause.
  - `choice` nil: no cause.
  - Farm gone: "the farm is no longer up".
  - Farm-first local pick: cause plus figures.
  - Unreadable pool under farm-first: reaches local only with no farms, which the `!farmUp` case catches.
  - All correct.
- **`localPickCause` / `localPickLine` split.** Same text as before. Correct.
- **`placeRun` farm-first handover.**
  - Fallback with the peer draining: one retry, which waits in `awaitPeers`. Correct.
  - Second fallback: local, with the stated cause. Correct.
  - Peer refused past grace: retries once, then `RouteHere` with the cause. Correct.
  - `keptOff` takes precedence. Correct.
- **`weighMachines` FarmFirst for tier0.** `PickMachine` picks the first peer with free slots. Correct.

**Findings:**

F1 — BLOCKING, design, `internal/gatecli/farmroute.go:121-122`
- **Summary:** A connected farm's BuildDown or Down is dated from the connection's `Since`, not from when the cause was set. So a redeploy or update that lasts longer than `farmlisten.RedialGrace` (30s) after connecting reads as refused past grace. A farm-first run then goes local at once instead of waiting up to `FarmFirstWait` for the new build.
- **Evidence:** `decideRoute` at `farmchoice.go:398` sets `RefusedPastGrace` from `now.Sub(refusal.since) > RedialGrace`, and `DecideRoute` at `route.go:114` only waits on a brief refusal. Down is set during a held connection by `markDown` and `markPeerDown`:
  - `deployRelease`, a deploy over SSH that restarts the server (`lymnet/farmlisten/deploy.go:476`)
  - `deploy.go:315` and `deploy.go:557`
  - `update.go:200`, cause text "takes this machine's release %d once its active runs end"
- **Why it matters:** The goal asks that a farm redeploy and a build mismatch during a deploy wait for the new build. Past 30s after connecting, this change sends the run local.

F2 — MEDIUM, design, `internal/gatecli/farmchoice.go:244-253` (the `placeTier` ticker branch)
- **Summary:** A farm-first run that is waiting for a farm lease when the listener starts draining is moved to a local wait, and is then granted locally with the cause "the farm is no longer up".
- **Steps:**
  1. The farm reads as `errListenerPending`, so its standing is Expected; `keep` covers only `errFarmExpected`.
  2. `DecideRoute` returns `RouteWait` with `LocalCandidate` true.
  3. The loop handles only `RouteFail`. On the next pass `candidates` is empty and `LocalCandidate` is true, so `weighMachines` picks local.
  4. The farm wait is ended at line 189 and a local wait starts.
- **Why it matters:** The goal says a listener restart should "hand a run over or wait … rather than run it locally". This path neither waits for the new listener nor hands the run over.

F3 — MEDIUM, design, `internal/gatecli/farmchoice.go:219-224` and `farmchoice.go:423`
- **Summary:** `FarmFirstWait` bounds only one `awaitPeers` call, and `started` is reset on every call. The total wait of a farm-first run has no bound.
- **Where the waits add up:**
  - `placeTier`'s first call.
  - Up to two more calls per failed grant (lines 219 and 224), repeated each time the loop takes the failed-grant branch.
  - Another full `placeTier` from `placeRun`'s handover (`farmroute.go:323`).
- **Flapping case:** A farm that comes up briefly, fails the request (which `lostBriefly` deems brief, so the peer is never marked) and goes pending again restarts a 2-minute wait each cycle.
- **Why it matters:** The goal asks for a "bounded window".

F4 — MEDIUM, design, `internal/gatecli/farmchoice.go:338`, with `farmroute.go:146` and `farmssh.go:803-818`
- **Summary:** Setting `asksForFarm` for farm-first makes a recent SSH start of the chosen peer's server count as an expected dial. When the peer machine is simply down, each farm-first call stamps a start at most once per `farmcore.StartRetry` (1m) and then waits for it. So nearly every farm-first run on a hub with a dead peer waits up to a minute before running local.
- **Evidence:** `startFarmInBackground` calls `touchStamp` before the detached start, gated by `StartDue` on `SinceLastStart`. `awaitedDial` returns a cause while `now.Sub(started) < farmcore.StartRetry`.
- **Why it matters:** The goal asks to wait for a restarting listener or a redeploy, not for a peer that is down. Before this change, a run with this machine as a candidate paid no wait for a peer that is down.

**Tool calls:**
1. grep for `markDown`/`markPeerDown` callers, and `deploy.go:452-500`: needed to know when Down is set during a held connection. My context had only the setter bodies.
2. `farmcore.StartRetry` and `farmssh.go:795-830`: needed the start-stamp gating and the retry span behind `awaitedDial`, which my context did not show.

No throwaway repositories were created.
