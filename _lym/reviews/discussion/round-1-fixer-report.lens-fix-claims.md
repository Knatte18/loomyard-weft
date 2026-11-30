```yaml
lens: fix-claims
outcome: reported
```

Task: check every claim the fix added to the decision record against the code at HEAD (fix-claims lens).

**F-a — MEDIUM.** Changed text: D5, "so a handed-back halt with only that marker is D5's, and so is a D3 hand-over whose successor driver failed to spawn", and the matching AC D5 row.
Summary: a failed-successor hand-over is tracked as `stale-build`, and `recordHalt` stamps it, so it is the existing `settle: orch` chase's halt and not D5's. D5 only takes halts with no stamp.
Evidence:
- `handOver` retracks the stop as `ClassStaleBuild` (D3, and `classOf` at `internal/sheddriver/stopidentity.go:39-40`).
- It then calls `d.handBack`, which runs `recordHalt` (`internal/sheddriver/drive.go:1251`).
- `recordHalt` stamps every non-empty class and maps a lym verdict to orch (`stopidentity.go:255-275`).
- `stale-build` has a table row (`internal/stopclass/stopclass.go:113`, `lymBound: 0`).
- The successor-spawn failure only logs "the run stays parked" (`drive.go:559`).

**F-b — MEDIUM.** Changed text: D5, "A halt is a wait by design when the stop record … carries the empty class, which `classOf` gives an awaiting stop that is no review or budget escalation, such as a relay stop."
Summary: `classOf` also gives the empty class to a restep and to a network-failure stop. Neither is a wait by design, so D5 would exempt those hand-backs and leave them unchased.
Evidence: `internal/sheddriver/stopidentity.go:43-44` (`case decision.Action == driveActionRestep, networkFailure(stop): return ""`).

**F-c — LOW.** Changed text: Constraints, "The drive's hand-back writes the driver park marker after every hand-back (`handBackRun`)", and D5, "which the drive writes after every hand-back and hand-over".
Summary: "every" is false. `handBackRun` writes the report and returns before `Park` for a friction-failed done.
Evidence: `internal/sheddriver/drivehandback.go:196-199` (`if h.DoneFrictionFailed { return nil }`).

**F-d — LOW.** Changed text: D4, "no live strand of the run's arbiter role (`loomengine.ArbiterRole`) reads through shuttle".
Summary: no shuttle lookup of a run's strands by role exists at HEAD. The record states the check as settled, and only the plan-writer note admits the lookup is unknown.
Evidence: a grep for `ByRole`, `StrandsOf` and `List(` under `internal/shuttle*` returned nothing. The arbiter's spec sets `Role: loomengine.ArbiterRole` (`internal/shedarbiter/prompt.go:178`).

These claims hold:
- D3's `handedOver` (`drive.go:513`) and the `binaryEligible` gate (`drive.go:1018`).
- D4's `driverStartGrace` on awake time (`runnotice.go:285`).
- D5's park-mark writers: the shared `NewDependencyAwait` (`loomshed/doc.go:148`).
- The raddle approval at `Raddle-Write` (`raddletable.go:94`) and its `proposed_session` field.
- `Beam-Await` (`pawlengine/beamawait.go:18`).
- D7's `gate_hold_min` as the no-tier bound (`dobbyengine/config.go:124`) and factor 0 (`gatehold.go:73`).
- D8's `ComputeTiming`, `TimingReport.Phases` and `runRecipes`. darn and hardener do hold phase tables (`timingspans.go:30-35`).
- D9's wall-clock existing chase (`severe.go:421`, `:431`) and `gatehold.go`'s `AwakeSince` over sleeps (`gatehold.go:114`).
- D11's `halt_chase_min` refusal (`config.go:168`).
- D13's `LookupAutonomy` (`tasksetting.go:54`).
- D10's `shuttleparity` tier0 seat tests (`seats_test.go:193`).
- D15's `intake close` verb (`boardcli/intake.go:116`).

Tool calls:
1. `timingspans.go:29-36`, the hand-over park, the Park wiring and `raddletable.go`: to check D8's recipe coverage, D5's hand-over and park claims, and the raddle row, which my context lacked.
2. Batten's Park seam, a shuttle role lookup and `drive.go:540-565`: to check the batten marker, D4's role lookup and the hand-over path, which my context lacked.
3. `ClassStaleBuild` in `stopclass` and `recordHalt` in `handBack`: to check whether a failed hand-over gets a settle stamp, which my context lacked.
