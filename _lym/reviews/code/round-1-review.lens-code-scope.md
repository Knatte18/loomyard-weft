```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decision record's goal points and Added after Discussion entries (code-scope lens).

**Decisions (the decision record alone is the answer key, so the goal points come from `## Goal` → `Delivers`/`Exports`, plus the Added after Discussion entries)**

- G1: the server's pool is the sum of the policy's caps, read at every lease and resized live, and its queue report carries the current pool.
- G2: the handoff carries no count, and the start no longer drains for fewer slots.
- G3: `gate.farm.slots` leaves every layer through a CrossMoves entry in gateslot's spec, never a silent drop.
- G4: `lym peer approve` prints the sum of the caps beside the default count for the machine's threads.
- G5: `gate.farm.tier_parallel` and `lym gate farm throttle` stay unchanged.
- X1 (Exports): gatecli's farm route reads the pool, and hubreconcile applies the CrossMoves entry.
- A1 (arbiter, 2026-12-16, F14): creel's machine mail stays on its Slack relay.
- A2 (parent, 2026-12-16, F15): D9 is accepted as written.
- A3 (parent, 2026-12-18): a drop form in the move table; machine layers retire the key as CategoryMachine with a warning naming the unset; scope widens to configengine, configsync and yamlengine.

**Per change → decision**

- C1: pool from policy. Covers `Policy.Pool`/`Record.Pool`, `readPolicy`, `admit` resize, `scheduler.resize`/`leaseSlots`/`pool`, Hello `Slots` = pool, `newScheduler(readPolicy(...).Pool())`, and the removal of `Options.Slots`/`NamedSlots` and the `DefaultSlots` sizing. → G1.
- C2: commit 8c4d3aa, where `resize` hands a peer's queued requests its current cap. → G1 ("resized live") and the tier1 acceptance line ("serves each peer up to its approved cap").
- C3: `QueueReport.Pool`, `sameAdmission` comparing the pool, `report` setting `Pool`, `ProtocolVersion` 16→17 (the message shape changed). → G1; the version bump is forced by the shape change.
- C4: farmserve handoff. `handOff` sends no `Slots`, `answerHandoff` no longer drains for more slots, the entry passes no `-slots`, the serve flag is parsed and ignored, the drain refusal wording changes, and the farmwire `Handoff`/`SlotsFlag`/`HandoffAnswer` docs change. → G2.
- C5: gatecli start and pair. The handoff carries no `Slots`, `offersSlots` and its test are removed, `farmSlotsLine` and the `farm_slots` field are removed, and the `farmdoc` and `farm start` help change. → G2; the `farm_slots` line and field removal is forced by G3.
- C6: gatecli `farmroute`. The Hello fallback fills `Pool`, and the placement trace logs `farm_pool`. → X1.
- C7: `farmthrottle` help text names the approved slots in place of the key. → forced by G3; the throttle's behaviour is unchanged, so G5 holds.
- C8: the drop form. Covers `CrossMove.Drop`/`Leaves` plus the configengine doc, `yamlengine.MoveDropped` in `MoveKeys`/`MoveBetween`, configsync's `moveAcrossModules` and lines, and configreg's `crossMoveTable`/`moveLines`. → A3. The configreg change is not in A3's package list, but it is forced: `crossMoveTable` reads every CrossMoves entry and would otherwise map the leaf to `gate` (`internal/configreg/runsettings.go:380`).
- C9: gateslot retirement. Covers the `RetiredKeys` entry as CategoryMachine, the `CrossMoves` drop entry, the removal of `FarmConfig.Slots`, the template line, the `FarmSlotsKey` validation and the categories entry, the `retiredFarmSlotsKey` rename, `warnRetiredFarmSlots`, and the doc lines. → G3 as amended by A3.
- C10: peercli `approve` result. Adds `pool_slots`, `default_slots`, `threads` and `pool_note` above the threads, the `threads` dep, help and doc. → G4, plus the D14 Bound ("named but never refused").
- C11: docs and pattern. `docs/gate-farm.md`, `docs/overview.md`, and the config-layers background's drop-entry text. → forced by G1–G4 and A3. The config-layers wording is the background describing A3; per A3 no PATTERN entry needed to change, and the edited Rule line only adds the drop-entry clause.
- C12: tests and kits. Covers farmkit `PeerPolicy`/`ProbeFlagsWithPolicy`/`Farm.PolicyFile`, the integration flag swaps, the new scheduler/socket/handoff/peerengine rows, and the config rows (yamlengine, configsync, runsettings, gateslot, configreg). → forced by C1–C10; they also carry the tier1 and tier0 acceptance lines.

**Per decision → changes**

- G1 → C1, C2, C3.
- G2 → C4, C5.
- G3 → C9, C8, C5 (removals), C7.
- G4 → C10.
- G5 → none needed. The tier_parallel code and the throttle behaviour are untouched; only the throttle help text changes (C7).
- X1 → C6 for the farm route. For hubreconcile, no change is needed: it reads every registered module's `CrossMoves` (`internal/hubreconcile/walk.go:771`, `events.go:34`), so the gateslot entry registers itself.
- A1 → none needed; the diff makes no creel change, which A1 asks for.
- A2 → none needed; it settles D9 and record text and asks for no code.
- A3 → C8, C9, C11.

**Findings**

None. Every change traces to a goal point or an Added after Discussion entry, or is forced by one that does, and every decision is built or needs no change. The commit log carries no `Pattern-Departure:` trailer, and none is needed.

Tool calls: none.
