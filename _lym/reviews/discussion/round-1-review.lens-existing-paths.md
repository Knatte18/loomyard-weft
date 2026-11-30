```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: I traced each decision's state against the code that already writes or reads it.

**Paths traced, per decision**

- D2, `shedarbiter.Call.settleFresh` budget count from the attempts on disk (`call.go:205`): survives. Moving the render first leaves the count and the `settleExisting` attach intact.
- D2, `settleExisting` on a later call at the same key (`call.go:149-175`): survives. With no attempt written, nothing is attached to.
- D3, `goDriver.handOver` (`drive.go:532-563`): its record/hand-back/release/spawn order survives being called from the judge-error path.
- D3, `driveFacts.HandedOver`, computed only for `binaryEligible` stops (`drive.go:1018-1024`): breaks as a source for D3's bound (finding 5).
- D3, `classOf` / `stopcount.go:69` treat `ClassStaleBuild` as no halt: survives.
- D4, `RunNotices.DriverAlive`, which reads a driver strand or a held driver, run or bootstrap lock (`runnotice.go:121`): survives as the "no driver" read.
- D5, `haltFacts`, which stamps no `settle:` when the tracked class is "" (`stopidentity.go:255`), and `classOf`, which returns "" for an awaiting stop that is no review escalation (`stopidentity.go`, the "wait by design" case): breaks (finding 1).
- D5, declared waits through the wait-reminder rows, which count only a child running at a row (`dobbyengine/doc.go`, wait reminders): breaks for awaiting-by-design stops (finding 1).
- D6, the quiet-notice condition and its zero-window off switch (`runnotice.go:60`, `Quiet`): survives as a read.
- D6/D8, `chaseStall`, whose interval runs on the wall clock (`severe.go:421`, `severe.go:431`): breaks the "less machine sleep" claim (finding 2).
- D7, the `gateHolds` notice memory in `Watches[slug].GateHolds`: survives.
- D7, `GateHoldFactor == 0` switches the notice off (`gatehold.go:73`): the record doesn't say what it does to the stall (finding 4).
- D7, `verifytree.ReadMarker`, which reads a dead pid as absent and carries no tier (`marker.go`): what bound applies is unclear (finding 4).
- D8, `reportengine.ComputeTiming` / `phaseMedians` over `runRecipes` (tapestry, jacquard, darn, hardener only): survives, since every other recipe falls to the 180-minute bound by D8's own rule.
- D9, the `severeRun` memory rebuild every tick (`severe.go:239-259`, `readRunStall`): breaks the covered-key promise (finding 3).
- D9, `holdSevere` / `liftStall` pause handling: survives.
- D13, intake import's note creation time: survives. `boardengine/intake.go` sets no `Created` from the issue, so a note is stamped at import, after the watermark.
- D14, `Store.promoteTo`, which sets recipe and `depends_on` in one write (`store.go:971-1020`): survives. The profile must be set by a separate upsert, and darn defaults to `light`.
- D15, `checkTaskCreation`, called from `board.go:191`, which judges creation only and has no release check today (`taskguard.go`): survives as an extension point.

**Findings**

1. **BLOCKING · design · `_lym/discussion/decision-record.md` D5**
   D5 reads every awaiting-by-design stop as an unsettled halt.
   - `classOf` gives an awaiting stop that is no review escalation class "" ("a wait by design"), and `haltFacts` returns empty `HaltFacts` for class "". So every planned awaiting hand-back carries no `settle:` stamp, including relay stops and the raddle split's approval wait.
   - D5's declared waits don't cover these stops. Wait-reminder rows count only a child *running* at a row, and the stops are not parks.
   - So D5 chases each of them after `beam.halt_chase_min`, and under `full` D9 posts them as severe. Yet role-autonomy says the split approval "is no halt you settle".
   - D5 can't tell a classless stop left by design from one left by a fault, and that second case is its stated purpose.
   - Evidence: `internal/sheddriver/stopidentity.go` (`classOf`, the awaiting "wait by design" case; `haltFacts`, line 255 returns empty facts when Class is ""); `contracts/orchrole/role-autonomy.md` ("A Sketch a motif run left").

2. **MEDIUM · design · decision-record D6, D8 (D1)**
   The stall clock ignores machine sleep, contrary to the record.
   - D6 and D8 say the time is measured less machine sleep and pauses. But the stall joins the existing chase, whose chase interval and severe interval run on the wall clock (`now.Sub(from)`). The record doesn't say the chase's clock changes.
   - After a laptop sleep, a stall is chased, and under `full` posted, on waking.
   - Evidence: `internal/dobbyengine/severe.go:421`, `:431`.

3. **MEDIUM · design · decision-record D9**
   The "covered" record has nowhere to live once the first stall ends.
   - `severeRun` rebuilds `next.Stalls` each tick from the current readings, so a stall leaves memory as soon as its condition lapses.
   - Example: a D4 stall ends when the orch's resume takes the driver lock. A hand-on at the same key then stamps `settle: orch`, and the existing halt chase fires again.
   - So "a later kind at the same key is recorded as covered" is undone. The record doesn't say covered keys must outlive the stall that covered them.
   - Evidence: `internal/dobbyengine/severe.go:239-259`, `readRunStall`.

4. **LOW · consistency · decision-record D7**
   - The gate-hold notice is off when `beam.gate_hold_factor` is 0. D7 adopts "its own condition and bound" without saying whether the factor 0 also turns the stall off.
   - A verify marker carries no tier, so "the same bound" is undefined for it. Is it the factor times which timeout, or `beam.gate_hold_min`?
   - Evidence: `internal/dobbyengine/gatehold.go:73`, `:200-214`; `internal/verifytree/marker.go`.

5. **LOW · consistency · decision-record D3**
   - The existing guard against repeating a hand-over, `facts.HandedOver`, is computed only for `binaryEligible` stops. An awaiting review escalation with an OK stop is not one, so it never reaches that check.
   - D3's bound "a hand-over already recorded at the same stop key under the same build" needs its own read of the settle records on the judge-error path. The record implies the existing check serves it.
   - Evidence: `internal/sheddriver/drive.go:1018-1024`; `internal/sheddriver/driverules.go:239-251`.

**Tool calls**

1. Dobby run-state constants and settle-stamp writers: needed which run states the severe loop reaches and who writes `settle:`.
2. `passes.go` run-state meanings and `stopidentity` settle sites: needed the run-state semantics and where halt facts are stamped.
3. `stopidentity.go:255-300` and `stopclass.Settle`: needed whether class "" stops get any settle stamp.
4. Batten states on a child halt, and intake `CreatedAt`: needed whether intake notes keep the issue's creation time, which D13's watermark depends on.
5. `innerrun.go` state dispatch and intake `Created`: confirmed batten handling of an awaiting child and that import sets no `Created`.
