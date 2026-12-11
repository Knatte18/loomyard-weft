---
round: 1
focus:
  - "internal/gateslot/chooser.go farmHasFreeSlots: the record asks for a free farm slot 'with no request queued ahead of it'; the code ignores queued requests below the run's priority and skips the run's own entry by worktree and tier alone. Settle whether that matches the record, and whether the holder simulation (take with time.Second) counts a hold, a holder past its expected end and a multi-slot run correctly."
  - "internal/gateslot/chooser.go ChooseMachine: FarmFirst overrides pickMachine before Pinned. Settle whether Choice.FarmFirst can end up true on a choice the pin or the no-farm early return decided, and whether a run already waiting on the farm keeps FarmFirst semantics without the move margin causing churn."
  - "internal/gatecli/farmchoice.go weighMachines: FarmFirst is set from e.placeOn and run.number > 0. Settle that a tier whose gate.tiers.<tier>.farm is false, and tier0, place as under auto on every path (first placement and the waiting loop's re-weighing), and that the tier filter itself is covered by a test or needs none."
  - "internal/gatecli/farmchoice.go moveLine and the placement record: settle that a farm-first move and a farm-first first placement both name farm-first, as the record asks for lym gate report and a run record, and whether lym gate report actually renders the new farm_first field."
  - "Scope of the values list: the record says every help and doc text listing beam.gate_host's values gains farm-first. Check internal/gatecli/run.go (placeOn comment still says auto, local or farm) and grep the rest of the tree, docs and skills for the old three-value list."
  - "internal/hubgeom/beammodes.go readFarmSetting and farmEnabledSetBy: settle that the layer shown for off and for the gate_host value is right (every non-machine layer maps to the root subject; gate_host read via TaskSettingChain(prime, \"\")), and that adding dobbyengine.GateHostKey to BoardSettingKeys is needed and enough for a gate_host write to re-render the README, given gate.farm already is listed."
  - "internal/boardengine/beammodes.go and its test: the Farm row now goes through settingText with RootSubject. Settle that the rendered forms (bold for root, italic with (default) or (machine)) match how the other settings show their layer, and that the renamed TestRenderToDisk_ShowsTheHubSettingsRows still checks what its name and comment claim."
  - "Test economy and the record's Tests section: the record asks for two placement tests and the README render test; the diff adds five chooser cases and one record case. Judge whether each extra case earns its place."
---

The diff has two commits: the farm-first placement (beamsetting, gatecli, gateslot) and the README Farm row (boardengine, hubgeom).
The focus entries above cover the placement rule against the record's wording, the tier and farm-flag guards, the record and report naming, places that list the values and may have been missed, and the Farm row's layer attribution.
