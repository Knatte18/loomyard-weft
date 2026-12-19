---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:121
    summary: A connected farm's Down or BuildDown refusal is dated from the connection's Since, so a deploy or update marked on a connection older than farmlisten.RedialGrace reads as refused past grace at once, and a farm-first run goes local instead of waiting for the new build.
    fix: "Date the refusal from when the cause was set, not from the connection. In lymnet/farmlisten/state.go add to Farm a field `DownSince time.Time` with tag `json:\"down_since,omitzero\"`, documented as when Down or BuildDown last went from empty to set. Set it under h.mu in every writer that sets either cause on a held farm: markDown (update.go), markBuildDown (update.go), markPeerDown (deploy.go) and recordProvision (accept.go). Set it to time.Now().UTC() when the farm had neither cause before and one is now set, and clear it when both are empty. In listenerLeaser.Farm (internal/gatecli/farmroute.go:121-122) use `cmp.Or(record.Farms[0].DownSince, record.Farms[0].Since)` as the farmRefusal's since. A record from an older listener has no down_since, and the cmp.Or falls back to the connection's time for it. Add a row to an existing table test that writes a listener state with a connected farm. The row holds a Down set later than RedialGrace after Since, and asserts that a farm-first decideRoute still waits. No test of listenerLeaser.Farm with a connected farm was found in internal/gatecli/farm_test.go, so which table takes the row is unverified. In _lym/landing/summary.md, under Build mismatch and deploy, replace the claim that the refusal is brief with what the code then does. Unverified: whether a deploy over SSH (deploy.go:557) clears Down before the farm redials. I did not read that redial path."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go#decideRoute
    summary: A farm-first run already waiting on a peer's lease when that peer's listener starts draining is moved to a local wait by placeTier's next weighing, and gets the cause the farm is no longer up, instead of waiting for the new listener.
    fix: "In decideRoute's switch (farmchoice.go:393), let the kept peer count as up for a farm-first run behind a draining listener too. Extend the case to `farm.err == nil, keep != \"\" && farm.peer == keep && (errors.Is(farm.err, errFarmExpected) || e.farmFirst() && errors.Is(farm.err, errListenerPending))`. Then the ticker branch of placeTier keeps the farm wait, and a lease the drain withdraws reaches the failed-grant branch, whose awaitPeers waits for the new listener. Add a row to TestPlaceTier_AcrossPeers or TestPlaceTier_FarmRequestLostWithTheFarm. In the row the peer turns errListenerPending while the farm wait is current, and the run must not take local slots. Unverified: whether a draining listener withdraws a queued lease request at once or leaves it queued. I did not read farmlisten's drain path."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go#awaitPeers
    summary: FarmFirstWait bounds one awaitPeers call only. started resets on each call, so placeTier's failed-grant branch (two calls each time) and placeRun's handover can wait several FarmFirstWait spans, without bound under a flapping peer, and the goal asks for a bounded window.
    fix: "Count the wait from one start per run. Give awaitPeers a `since time.Time` parameter and use `time.Since(since)` as decideRoute's waited, both in its first reading (now 0) and in its loop. Give placeTier the same parameter, passed to each of its awaitPeers calls (farmchoice.go:139, 219, 224). In placeRun (farmroute.go:293), pass wait.start, the slotWait start it already takes before the loop, so the handover's second placeTier counts on from the first. Leave the ticker branch's decideRoute at 0. In route.go, reword the FarmFirstWait doc comment to say that it bounds a run's whole wait for peers. Add a row to TestAwaitPeers whose since lies FarmFirstWait in the past, for a farm-first run with a draining listener, and expect RouteHere with no wait."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/landing/summary.md
    summary: The description's Tests section says none of these were run but does not name the changed tier1 tests TestFarmLeaseFlowsOnOneLiveFarm and TestFarmWorktreeFlowsOnOneLiveFarm, nor the call that runs the three changed tier1 tests.
    fix: "In _lym/landing/summary.md's Tests section, add a line naming TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle and TestFarmWorktreeFlowsOnOneLiveFarm as not run. The line gives the call that runs them: `lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmWorktreeFlowsOnOneLiveFarm)$'`."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/template.yaml:15
    summary: The beam.gate_host settings text still says farm-first sends a run of tier1 or above to the farm, else places as auto. The diff makes tier0 go to the farm too and makes farm-first wait a bounded time for a peer expected to take runs again.
    fix: "In the gate_host comment of internal/dobbyengine/template.yaml, replace `farm-first (the farm whenever it has a free slot for a run of tier1 or above, else as auto)` with `farm-first (the farm whenever it has a free slot for a tier run, tier0 included, waiting a bounded time for a peer expected to take runs again, such as through a listener's restart, else as auto)`."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go:338
    summary: Setting the leaser's asksForFarm for farm-first makes a recent SSH start of the chosen peer's server an expected dial. On a hub whose peer machine is simply down, each farm-first run waits up to farmcore.StartRetry for a start the call itself stamped before running locally. Before, such a run paid no wait.
    fix: "Two choices for the author. (a) Accept the wait for a started server, and say in the GateHostFarmFirst comment and in farmdoc.go that a farm-first run also waits for a start of the farm's server over SSH. (b) Narrow it: add to listenerLeaser a field `awaitsStart bool`, set it in peerFarms to `e.asksForFarm() || len(e.keptOff) > 0` without farm-first, and have awaitedDial's SSH-start branch (farmroute.go:146) require it. A farm-first call then awaits only a fresh listener's first dial. Add a row to the asksForFarm table test in internal/gatecli/farm_test.go (the one around line 238) for the narrowed case."
  - id: F7
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/farmroute.go#runFarm
    summary: A farm-first run on the farm when a redeploy restarts the farm's server ends with no verdict and still reruns on this machine, which the description keeps as unchanged. The goal's Why counts these local reruns, and its Change asks a farm redeploy to hand a run over or wait rather than run it locally.
    fix: "Two choices for the author. (a) Build it: in runFarm's no-verdict rerun, for a farm-first run whose peer reads as pendingFarm (farmNamed(e.peerFarms(), peer)), place the rerun as placeRun places the first attempt, so it waits for that peer through awaitPeers, as the kept-off branch already sends its rerun to a peer. (b) Accept the gap, which needs the parent's ruling, and keep the description's statement. Unverified: whether a deploy restarts the server under an active run or waits for active runs to end. update.go:200 names a release taken once active runs end, and deploy.go:459 names a deploy that restarts the server."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/farmcore/route.go:30
    summary: The PeerStanding.Expected comment still says only a run with no local candidate waits for it, and the RouteWait comment still says the run waits since no candidate takes a run that may not run here. DecideRoute now also returns RouteWait for a farm-first run with a local candidate.
    fix: "In lymnet/farmcore/route.go, replace the Expected comment's line `Only a run with no local candidate waits for it.` with `A run with no local candidate waits for it, and a farm-first run for up to FarmFirstWait.`. Replace the RouteWait comment with `RouteWait waits, since no candidate takes the run now and a peer is expected to: a run that may not run here, or a farm-first run within FarmFirstWait.`."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmdoc.go:281
    summary: The package doc now says a call asks for the farm by a beam.gate_host of farm or farm-first. The method asksForFarm, which decides whether a barred run prints its stay line, still means farm alone, so the doc's term and the method's name disagree.
    fix: "In internal/gatecli/farmdoc.go, reword the two sentences at lines 280-281 to `A call that expects the farm also expects a dial in two more cases.` and `It expects the farm by its --host or beam.gate_host of farm, its beam.gate_host of farm-first, or its upkeep key.`. Change the later `A call that does not ask for the farm` to `A call that does not expect the farm`, so the term asks for the farm keeps the method's meaning."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger section calls the door two-way though the diff changes what beam.gate_host farm-first means (tier0 now goes to the farm, and runs wait for an expected peer). Its blast radius gatecli names less than the diff can break, since the Farm reading of a down farm and the lymnet/farmcore route change placement under every host setting.
    fix: "In _lym/landing/summary.md's ## Merge danger section, set `**Door:** one-way` and `**Blast radius:** gate`."
---

The diff builds most of the goal. Farm-first takes tier0, a farm-first local pick records a cause, and a run started during a listener drain waits for the new listener and starts it; the new tier1 step pins that case.
The redeploy and build-mismatch half of the first change bullet does not hold in practice (F1). Two paths of the listener-restart half still end local or overrun the bound (F2, F3).

### [BLOCKING] A deploy's down cause reads as a refusal past grace from the start

**Location:** `internal/gatecli/farmroute.go:121`

**Issue:** `listenerLeaser.Farm` returns `&farmRefusal{since: record.Farms[0].Since, ...}` for a farm with `BuildDown` or `Down`.
`Since` is when the connection was made, but `markDown` (`lymnet/farmlisten/update.go:295`, called at `update.go:200` and `deploy.go:315`, `deploy.go:476`) and `markPeerDown` (`deploy.go:442`, called at `deploy.go:557`) set `Down` on a connection already held.
`decideRoute` (`farmchoice.go:398`) then sets `RefusedPastGrace` from `now.Sub(refusal.since) > farmlisten.RedialGrace`, and `DecideRoute` (`route.go:114-115`) counts such a peer as unable.
So when a deploy or update is marked on any connection older than 30 seconds, a farm-first run goes local at once and does not wait for the new build, which the goal's first change bullet asks for.
The description's claim that the refusal is brief because the farm dials again holds only for a cause set within 30 seconds of connecting.

### [MEDIUM] A farm wait behind a listener that starts draining moves here

**Location:** `internal/gatecli/farmchoice.go#decideRoute`

**Issue:** In `placeTier`'s ticker branch, the peer behind a draining listener reads `errListenerPending`.
`keep` covers only `errFarmExpected`, so the peer is Expected, not Up.
`DecideRoute` returns `RouteWait` with `LocalCandidate` true, and the loop handles only `RouteFail`.
On the next pass `candidateFarms` is empty, `weighMachines` picks this machine, and the farm wait is ended (`farmchoice.go:185-203`).
The local grant then records the cause "the farm is no longer up".

### [MEDIUM] The farm-first wait is bounded per call, not per run

**Location:** `internal/gatecli/farmchoice.go#awaitPeers`

**Issue:** `started := time.Now()` is taken in each `awaitPeers` call.
`placeTier` calls it first, and then up to twice per failed grant (`farmchoice.go:219`, `224`).
`placeRun`'s handover (`farmroute.go:323`) runs a whole `placeTier` again.
A peer that comes up, fails the request (`lostBriefly` counts it as brief) and goes pending again restarts a fresh `FarmFirstWait` each cycle.
The `FarmFirstWait` doc comment says it is how long the run waits, which the code does not bear out.

### [MEDIUM] Changed tier1 tests left unrun are not all named

**Location:** `_lym/landing/summary.md`

**Issue:** The rubric's list of changed tests left unrun names `TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmListenerLifeCycle` and `TestFarmWorktreeFlowsOnOneLiveFarm` in `internal/gatecli`.
The description names only `TestFarmListenerLifeCycle`, and gives no call that runs them.

### [MEDIUM] The beam.gate_host settings text still describes the old farm-first

**Location:** `internal/dobbyengine/template.yaml:15`

**Issue:** The settings text says farm-first sends "a run of tier1 or above, else as auto".
The diff sends tier0 too and adds the bounded wait, so the text users read for the setting is now wrong.

### [MEDIUM] Farm-first now waits for a down peer's SSH start

**Location:** `internal/gatecli/farmchoice.go:338`

**Issue:** With `asksForFarm` set for farm-first, `awaitedDial` (`farmroute.go:146`) counts a start over SSH less than `farmcore.StartRetry` old as an expected dial.
`startFarmInBackground` (`farmssh.go:803-818`) stamps such a start at most once per retry span, on every call while no farm is connected.
On a hub whose peer machine is off, most farm-first runs therefore wait up to that span before they run here.
The description says this is deliberate, but the goal names waits for a listener restart and a redeploy, not for a peer that is down.
The author has to choose.

### [MEDIUM] A run with no verdict during a redeploy still reruns here

**Location:** `internal/gatecli/farmroute.go#runFarm`

**Issue:** The description keeps the no-verdict rerun on this machine unchanged.
The goal's Why counts 15 such reruns as churn, and its Change asks a farm redeploy to hand a run over or wait.
Whether a deploy ever ends an active run could not be settled from the code read, so this is the author's choice to make or the parent's to accept.

### [LOW] farmcore comments still say only a run with no local candidate waits

**Location:** `lymnet/farmcore/route.go:30`

**Issue:** The `PeerStanding.Expected` and `RouteWait` comments describe the waits as they were before the change.

### [LOW] "Asks for the farm" now means two things

**Location:** `internal/gatecli/farmdoc.go:281`

**Issue:** The package doc widens the term to farm-first, while `asksForFarm` and the `placeRun` comment that reads it keep it to farm.

### [LOW] Merge danger door and blast radius

**Location:** `_lym/landing/summary.md`

**Issue:** The rubric makes a `two-way` door a finding when the diff changes what a config setting means, and this diff changes the meaning of `beam.gate_host: farm-first`.
The blast radius names `gatecli` alone, but the changed reading of a down farm and the `lymnet/farmcore` route change affect gate placement under every host setting.

## Rejected

- No test pins `listenerLeaser.Farm`'s new BuildDown/Down reading (noted by code-affected-set): folded into F1, whose fix adds the row the corrected dating needs.
- Code-scope's second finding, that the deploy case is unbuilt: the same defect as F1, deduplicated there.
- A `TestPlaced_ALocalGrantWithTheFarmGoneSaysTheFarmWentDown` name that now covers more than it says: no rule asks for a rename, and the affected-set lens raised no finding on it.
- The tier1 step `runOnTheFarmThroughAListenerRestart` fails without the change: the old `DecideRoute` returns `RouteHere` for a farm-first run with a local candidate, so the wait line it waits for never prints. The step meets the record's tier1 test, though `//lym:only finalize` runs it only at finalize.
