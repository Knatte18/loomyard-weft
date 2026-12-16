```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside the lines it touches.

## List: per change, the affected set

1. **Placement over every live peer** (was the chosen peer alone)
   - Covered: `placeTier`, `ChooseMachine`, `Record`, `internal/gatecli/doc.go:407`, the placement section of `farmdoc.go`, `internal/gateslot/doc.go`, and their tests.
   - Not covered: `docs/gate-farm.md:139`, the `lym gate farm listen` help at `farm.go:275`, `farmdoc.go:142`, the `listenerLeaser.peer` comment and its wrong-peer message, the throttle readers in `placeRun` and `farmThrottle`, and the status readers.
2. **`farm` no longer falls back here**
   - Covered: the placement section of `farmdoc.go`.
   - Not covered: `internal/dobbyengine/template.yaml:14`, `beamsetting.go:137-138`, `run.go:435`, `gatecli/doc.go:205`.
3. **`lym peer keep-off`, record and policy field**
   - Covered: the `peercli` and `peerengine` docs, command help, `farmserve/doc.go`, farmkit's policy writer, the guard row and its tests.
   - Not covered: `docs/gate-farm.md`, `docs/overview.md:402`, and the wording of the grant refusal.
4. **`Pairing.Row`**
   - Covered: all three pairing builders (SSH start, relay, `newFarmPairing`), the decode test, and stored pairings without a row, which are refused only while a row is kept off.
5. **Provision answered down for a kept-off row**
   - Covered: lease paths and the queue report.
   - Not covered: lifting the down state when keep-off is removed.
6. **`Farm()` returns `*farmRefusal`**
   - Covered: `decideRoute`. The message text is unchanged.
7. **`ChoiceRecord.Peer`, `Choice.Peer` and `FarmHost`**
   - Covered: the field is additive, and existing readers use `farm_host`. `notePlacement` does not log the new field, which is no defect.
8. **Commit trailers and declared PATTERN changes**
   - No entry is declared and no trailer is used. I found no `PATTERN.md` or `pattern/` text the diff makes false, in the parts I read.

## Findings

**1. BLOCKING, design: `internal/farmserve/connection.go:437`**
- **Summary:** removing keep-off on the serving machine does not restore service on the connection already held.
- **Evidence:**
  - `beginProvision` runs once per connection (`provisionSeen`, lines 434-436). It calls `finishProvision(refusal)`, which sets `c.down` (line 480).
  - `queueLease` refuses every later lease from `c.down` before it reads the policy (lines 549-554). Nothing resets `c.down` or closes the connection when the policy changes. `reportQueue` only sends a new report.
- **Effect:** after `lym peer keep-off --remove`, the queue report clears its refusal, so `listenerLeaser.Farm` reads the peer as up (`farmroute.go:108`). Each request is still refused with the stale keep-off cause, and the peer is marked failed. On a hub that keeps the row off itself, the run halts. `lym gate status` also stays down, through `Farms[0].Down` (`farmlisten/state.go:197`). The way forward the refusal prints therefore does not work until a reconnect.
- **Fix:** close the connection, or provision again, once the keep-off refusal lifts. Add an assertion for it.

**2. MEDIUM, design: `internal/gatecli/farmroute.go:273-284`**
- **Summary:** the throttle of the first peer's machine is applied to a run granted on any peer.
- **Evidence:** `placeTier` limits the throttle to the first peer (`peerThrottle`, `farmchoice.go:391`). `placeRun` still reads `e.farmThrottle()` with no peer, records `throttled_until`, and passes `throttle.on()` to `runFarm`.
- **Effect:** a run on the second peer is sized as throttled and reported as `farm-throttled`.
- **The reverse gap:** `farmThrottle` returns none when the first peer is own-user (`farmthrottle.go:242`). A throttled farm-user peer listed second then takes unthrottled runs. `docs/gate-farm.md` says the throttle holds the machine "for every tier this machine sends there". The change description says the throttle applies to the first peer alone, so this half is a known choice that leaves the doc false.
- **Fix:** resolve the throttle by the peer that granted the lease.

**3. MEDIUM, consistency: `docs/gate-farm.md:139`**
- **Summary:** the farm document still says "A gate call sends its runs to the chosen peer alone", and it never mentions keep-off.
- **Evidence:** line 142 lists the verbs that rewrite the peer setup script without `keep-off`, though `SetKeptOff` rewrites it and bumps its revision. `docs/overview.md:402` lists the `lym peer` verbs without `keep-off`. The diff touches no file under `docs/`.
- **Fix:** describe placement over connected peers, keep-off and its exemptions there, and add the verb to both lists.

**4. MEDIUM, consistency: `internal/dobbyengine/template.yaml:14` and `internal/beamsetting/beamsetting.go:138`**
- **Summary:** both still say a `farm` run uses this machine while no farm is connected, but it now fails.
- **Evidence:** the template says "and this machine while no farm is connected". `DecideRoute` returns `RouteFail` for `FarmAsked` (`route.go`), and `farmPinned` sets that from `beam.gate_host: farm`.
- **Effect:** an operator who reads the config comment sets `farm` expecting a fallback and gets halted gate calls.
- **Fix:** state that the run waits for an expected peer and otherwise fails. Keep the clause on tiers that cannot go to a farm.

**5. MEDIUM, consistency: `internal/gatecli/farm.go:275` and `internal/gatecli/farmdoc.go:142`**
- **Summary:** the `lym gate farm listen` help and the package doc still say runs go to the chosen peer alone.
- **Evidence:** both say a further peer's farm "is held and shown and takes no run". That contradicts the changed `internal/gatecli/doc.go:407` and the placement section of `farmdoc.go`.
- **Fix:** say a call weighs every connected live peer.

**6. LOW, consistency: `internal/gatecli/farmroute.go:58, 68, 105`**
- **Summary:** `listenerLeaser` now serves any live peer, but its comments and one message still call that peer the chosen one.
- **Evidence:** the message reads "the hub's chosen peer is %s" with `l.peer`, which is wrong for every peer after the first.
- **Fix:** word all three for the peer the leaser asks.

**7. LOW, consistency: `internal/peercli/verbs.go:42, 44`**
- **Summary:** `keep-off` is refused with "this verb grants a peer access to this machine", which is false for `keep-off <row>`.
- **Evidence:** `runKeepOff` calls `refuseGrant` unchanged. The guard steer has the same wording (`shellguard/rows.go:399`), and `peercli/doc.go` now says `keep-off` grants.
- **Fix:** use wording that covers verbs that change which work this machine takes.

**8. LOW, consistency: `internal/gatecli/run.go:435` and `internal/gatecli/doc.go:205`**
- **Summary:** both justify refusing a farm call with "a farm tier run falls back to this machine when the farm cannot take it".
- **Evidence:** placement under `--host farm` no longer falls back. A rerun here after a farm attempt with no verdict still exists (`farmroute.go:466`), so the refusal stays right and its stated reason is now too broad.
- **Fix:** name the rerun after a farm attempt, or a barred tier, as the reason.

**9. LOW, consistency: `internal/gatecli/farmthrottle.go:356` and `internal/hubview/farm.go:237`**
- **Summary:** the status bar and the hub page judge the farm by the first peer alone.
- **Evidence:** both call `record.DownReason(live)` without `For`. With the first peer down and a second one up, they show "down" while runs go to the second peer.
- **Fix:** show the farm as up when any live peer takes runs, or defer it as a note if the parent holds it out of scope.

## Tool calls

1. Searched the code and docs for single-farm placement wording. My context held only part of the docs.
2. Searched for other descriptions of the peer verbs, the guard row and `beam.gate_host`. My context lacked those outside the changed packages.
3. Read the package docs of `farmserve`, `gatecli` and `gateslot` around the changed passages. My context held only the diff hunks.
4. Read the status readers (`hubview/farm.go`, `farmBarState`) and the guard steer text. My context had only their names.
5. Read `beamsetting.go`, the farm section of `docs/overview.md`, the `farm listen` help, `run.go:428-442` and the `gate_host` template line. The searches showed only single lines. The golden-file search in this call failed, so I did not check whether `settings-golden.json` holds the old guard pattern; its test is the gate's to report.

I created no throwaway repository.
