```yaml
lens: row-validity
outcome: reported
```

Task: the row-validity lens over the plan, read as fork0 wrote it. The emphasis is on card 10's routed verbs and card 11's new step 10.

**Findings**

1. **MEDIUM. Overview "Tests" and card 10: no row reaches orch's tented `status`.**
   - The overview says orch's tented `status` and `stop` forward to "card 2's brokered `Status` and `StopStrand`, whose rows hold them".
   - Card 2's `TestRunner_Brokered` rows include `StopStrand` sending `End`. No row drives `BrokerReed.Status` or `BrokerReed.ResolveStrandGUID`, so the listing-to-`StrandStatus` mapping is reached by no tier0 row.
   - Card 10's own `brokeredOrchStrands.Strands`, which sets `Down` to `reedengine.DownPaneDead` on a strand that is not live, is reached by no test either. `orchroute.ReadingOf` returns `Live: strand.Live, Down: string(strand.Down)` (`internal/orchroute/live.go:77-86`), so a wrong mapping gives a wrong `strand_down` with nothing to catch it.
   - Fix: add a row to `TestRunner_Brokered` where `NewBrokerReed(fakeBroker).Status()` answers a listed strand's GUID, name and liveness, and `ResolveStrandGUID` finds it by full name. Or drop the claim from the overview and card 10.

2. **LOW. Card 11 step 10: the "brokered child of the caller" is not pinned to a strand that exists at that step.**
   - Step 2's child is relaunched in step 6, and step 7 ends it through the caller's `end <child>`.
   - Step 8's "a brokered `lym shuttle run`" does not say it runs from the caller's pane, so its strand may not be one the caller started.
   - Under D4, a task's `end` takes only strands it started. A child whose starter is not the caller would make `lym reed remove` refuse for scope, not exit 0.
   - Fix: step 10 names the run it removes, such as a fresh tented `lym shuttle run` from the caller's pane.

3. **LOW. Card 10, orchcli `wireTented`: the card's claim does not match the code.**
   - The card says `wireTented` "calls `Access` over the inputs `wireCLI` loaded".
   - `wireCLI` keeps the reed config and the reed geometry only as locals (`reedCfg`, `reedGeom`, `internal/orchcli/cli.go:264-273`). `orchCLI` has no field for either, so `wireTented` cannot read them from `c`.
   - Fix: the card says `wireTented` loads them again, or `wireCLI` returns them.

4. **LOW. Card 10, reedcli: production now sets a field documented as a test seam.**
   - `wireTented` sets `reedCLI.strands`, whose doc says "strands and spawnRemove are test seams for the strand verbs. nil means the real engine" (`internal/reedcli/cli.go:58-61`).
   - The card edits `internal/reedcli#reedCLI` but does not say that comment changes.
   - Fix: the card states that the field's doc comment is rewritten to name the tented adapter.

Rows with nothing to report:
- Card 1's three `TestDaemon_Lifecycle` rows.
- Card 2's rows other than the gap in finding 1.
- Card 3's `TestClient_SpeaksTheBrokerVerbs`.
- Card 4's `TestAccess`.
- Card 8's `TestCall_SpawnPath` case.
- Card 9's `TestCreelCLI` subtest.

These were carried from the archive unchanged, and I found no new defect in them. Card 10's refusals of `remove --detach` and `remove --recursive` each have a named input that reaches them, and nothing upstream rejects that input.

Tool calls:
- Read `orchroute.ReadingOf` and `reedengine.StrandStatus` (`internal/orchroute/live.go:60-130`, `internal/reedengine/lifecycle.go:70-95`). My context did not have how `strand_down` comes from a `StrandStatus`, which finding 1 rests on.
