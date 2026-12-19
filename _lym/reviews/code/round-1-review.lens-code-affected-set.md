```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each changed signature, output or behaviour, I checked its callers, tests, docs, settings texts and rules.

**Per change, the set found and whether the diff covers it**

1. `decideRoute` gains a `waited` argument, and `farmcore.RouteFacts` gains `FarmFirst` and `Waited`.
   - Callers: `farmchoice.go:245`, `424` and `439`. All three are updated.
   - `farmcore.DecideRoute` is called only from `decideRoute`; `route_test.go` gains rows. Covered.
   - Doc comments of `DecideRoute` and `RouteFacts`: updated.
   - `PeerStanding.Expected` comment (`route.go:30`, "Only a run with no local candidate waits for it."): **not updated**.
   - `RouteWait` comment (`route.go:67`): **not updated**.
2. `awaitPeers` and `startPendingListener` now wait for, and restart the listener for, a farm-first run.
   - Doc comments: updated.
   - `TestAwaitPeers`: gains a row. Covered.
   - `farmdoc.go`: updated.
   - `PATTERN-daemon-wakeups`: lists the slot wait in `farmchoice.go`. The new wait is bounded and wakes once per choice period, so nothing in that entry is stale. Covered.
3. The leaser's `asksForFarm` now includes farm-first.
   - `farmdoc.go:281` now says a call "asks for the farm" by a `beam.gate_host` of farm or farm-first.
   - The method `e.asksForFarm()` (`farmroute.go:370-375`) still returns true only for farm. It decides whether a barred run prints its stay line (`farmroute.go:276`, `288`; `farmdoc.go:275`).
   - So the package doc's term "asks for the farm" no longer matches the method of that name. Partly covered (see finding 3).
4. `listenerLeaser.Farm` now returns a `farmRefusal` for a farm whose `BuildDown` or `Down` is set.
   - Readers: `pendingFarm`, `decideRoute`'s refusal case, `lostBriefly`, `farmsCause` and `failPlacement`. All take `*farmRefusal` generically.
   - `farmdoc.go:278-279` and the `Farm` doc comment: updated.
   - No test pins the new case: neither `TestAwaitPeers` nor any `listenerLeaser.Farm` test has a row for `BuildDown`/`Down`. This is a coverage question for another lens; I'm noting it only.
5. Farm-first tier0 and the `GateHostFarmFirst` meaning.
   - `beamsetting.go` comment: updated.
   - `farmdoc.go:330-333`: updated.
   - `weighMachines` doc: updated.
   - `TestPlaceTier_AcrossPeers`: gains a row. Covered.
   - `gateslot/doc.go:108` and `chooser.go`: these say nothing about tiers, so they still hold.
   - `hubview` and `docs/hub-view.md`: they only name the value. They still hold.
   - `internal/dobbyengine/template.yaml:15`, the settings text for `beam.gate_host`, still says farm-first sends "a run of tier1 or above, else as auto": **not updated**.
6. `placed` gives a farm-first local grant a cause, and `localPickCause` is split out of `localPickLine`.
   - Callers: `localPickLine` at `farmroute.go:336`; its test is `farm_test.go:721`. Its output is unchanged, so that test still holds.
   - `TestPlaced_ALocalGrantWithTheFarmGoneSaysTheFarmWentDown` gains a farm-first row. Covered.
   - That test's name now covers more than it says. This is a nit and I'm not raising it.
7. The `placeRun` handover retry.
   - Its doc comment and `farmdoc.go:340` are updated.
   - No test drives the `handedOver` branch: `TestFarmListenerLifeCycle`'s new step reaches the drain through `awaitPeers`, not through a withdrawn lease. I'm noting it for the coverage lenses.
8. Commit message and trailers.
   - The single commit `886773003` carries no trailers and needs none: the answer key is a decision record alone with no bug fix, and nothing in the range is loosened.
   - The message's claims match the diff.
   - No PATTERN changes are declared, and the diff touches no `PATTERN.md`. Covered.

**Findings**

1. **MEDIUM, `consistency`.** Location: `internal/dobbyengine/template.yaml:15`.
   - The `beam.gate_host` settings text still says farm-first sends "a run of tier1 or above, else as auto". The diff makes tier0 go to the farm too, and makes farm-first wait up to `farmcore.FarmFirstWait` for an expected peer.
   - This is the setting's user-facing description, and the goal's change bullet "tier0 goes to the farm whenever the farm has a free slot" contradicts it.
   - Evidence: `template.yaml:15` against the diff at `beamsetting.go:141-143` and `farmchoice.go:564`.
2. **LOW, `consistency`.** Location: `lymnet/farmcore/route.go:28-30` and `route.go:67`.
   - The `PeerStanding.Expected` comment still says "Only a run with no local candidate waits for it.", but `DecideRoute` now also waits for a farm-first run with a local candidate (`route.go:111`).
   - The `RouteWait` comment says the run waits "since no candidate takes a run that may not run here". Farm-first now gets `RouteWait` for a run that may run here; `route_test.go`'s row expects `RouteWait` with `LocalCandidate: true`.
3. **LOW, `consistency`.** Location: `internal/gatecli/farmdoc.go:281` against `farmroute.go:276` and `370-375`.
   - The package doc now defines "asks for the farm" to include a farm-first `beam.gate_host`.
   - `e.asksForFarm()`, whose doc says "Such a call prints why a tier run stays on this machine", still excludes farm-first. So `placeRun`'s comment "prints it only when the call asks for the farm" no longer matches the code under the package doc's definition.
   - The fix is either to word the farmdoc sentence as expecting a dial rather than asking for the farm, or to state the farm-first difference.

Tool calls:
1. A grep across the repo for farm-first mentions, "tier1 or above" and callers of `decideRoute`, `DecideRoute`, `awaitPeers` and `localPickLine`. My context held only the diff's files, not the rest of the affected set.
2. A grep of the files that hit for their farm-first lines (settings template, `gateslot`, `hubview`, `docs`, `cli`, `report`), to see whether each text still holds.
3. A grep for other "tier1 or above" texts and for "asks for the farm"/`asksForFarm` wording across `gatecli`. That word's two meanings weren't in context.
4. Read `run.go:458-472` (`tmuxTierRefusal`'s "asks for the farm"), `gateslot/doc.go:100-114` and the daemon-wakeups pattern lines, to check for stale farm-first and wait wording.

I created no throwaway repository.
