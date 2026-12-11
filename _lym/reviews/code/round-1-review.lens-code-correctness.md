```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function or branch the diff adds or changes, I ran one concrete case through the code.

**Cases run**
- `gateslot.farmHasFreeSlots` (`internal/gateslot/chooser.go:251-268`):
  - Hold set gives false. Correct.
  - A queued request from another worktree at the run's own priority gives false. Correct.
  - A queued request at lower priority is ignored, and the run's own entry (same worktree and tier) is skipped. Correct: `farmserve/scheduler.go:99` inserts a new request ahead of every lower-priority one, and `grantHeads` grants strictly from the head.
  - Slots=2 with one holder of 1 slot past its expected end, run asking 1: the queue frees at [1s, 0] and `startOf(1)` is 0, so true. Correct.
  - The same farm with the run asking 2: `startOf(2)` is 1s, so false. Correct (multi-slot run).
  - Run asking 0 (every slot) on an idle farm of 2: `slotsFor(0)` is 2, `free[1]` is 0, so true. Correct.
  - A holder with Slots 0, or with more slots than the report holds, takes every slot. Correct.
- `gateslot.ChooseMachine` override order: `weighMachines` sets `Pinned` only for `farm` and `FarmFirst` only for `farm-first`, so the two never meet. `Choice.FarmFirst` stays false on a pinned choice and on the no-farm early return (`chooser.go:228-230`). Correct.
- Margin churn: a farm-first run waiting locally moves to the farm with no margin once a slot is free. If the farm then fills, `pickMachine` applies the 10% margin before it moves back, as under `auto`. When a run moves away from the farm while its grant is in flight, `endWait` keeps the grant (`farmchoice.go:129`). Correct.
- `Placement.Record` copies `choice.FarmFirst` into the record. Correct.
- `gatecli.weighMachines`:
  - Tier0 (`run.number` 0) gives `FarmFirst` false. Correct.
  - A tier with `gate.tiers.&lt;tier&gt;.farm: false` is stopped by `farmBar` and `notePlacement` (`farmroute.go:241`) before `placeTier`, so it never reaches this function, on the first placement and in the waiting loop alike. Correct.
  - An unreadable local pool takes the existing path, unchanged. Correct.
- `--host farm-first`: validated against `GateHostValues()` (`run.go:402`), which now holds the value. Correct.
- `gatecli.moveLine`: a farm-first move is always local to farm, since a move happens only when `choice.Machine != current.machine`. The `!farmUp` branch comes first. A farm-to-local move has `FarmFirst` false and takes the finish line. Correct.
- `hubgeom.readFarmSetting`:
  - Farm enabled, root sets `gate_host: farm-first` gives `{farm-first, root}`. Correct.
  - Farm enabled, template only gives `{auto, ""}`. Correct.
  - Farm disabled, machine file sets `farm.enabled` gives `{off, machine}`. Correct.
  - Farm disabled, no file sets it gives `{off, ""}`. Correct.
  - The farm-enabled error branch is unreachable (finding 2).
- `hubgeom.farmEnabledSetBy`: `Layers` returns default, worktree, machine, local, base first, and the template is left out. The loop walks from the highest layer. `farm` is neither an open map nor a whole entry (`gateslot/config.go:215`), so `LeafPaths` yields `farm.enabled`. Correct.
- `boardengine.hubSettingsTable` Farm row through `settingText(…, RootSubject)`:
  - Unread gives "not read".
  - Set by the root gives bold.
  - Set by the template or the machine gives italic with "(default)" or "(machine)".
  - Correct.
- `BoardSettingKeys` gains `GateHostKey`: `touchesBoardSetting` cuts the top key, so a `beam` write of `gate_host` now re-renders the board. `gate.farm` was already listed. Correct.

**Findings**

1. LOW · design · `internal/gatecli/farmchoice.go:123-124,149`
   The run record's `farm_first` reflects the last weighing before the grant, not the weighing that placed the run.
   - Case: a farm-first run moves to the farm on a free slot. At the next tick, before the grant, another request takes the slot. That weighing has `FarmFirst` false and keeps the run on the farm by the margin. The farm grant is then recorded through `last` with `farm_first` absent and the finishes shown as deciding.
   - The reverse also happens: a run moved by the finishes is recorded as farm-first when its last weighing found a free slot.
   - The record asks that the placement record name farm-first as what decided.
   - Evidence: `farmchoice.go:123-124` overwrites `last` on every weighing, and `farmchoice.go:149` passes `last` rather than `current.record` to `place`.
   - Fix: record the grant with `current.record`, the weighing that started the wait it came from.

2. LOW · design · `internal/hubgeom/beammodes.go` `readFarmSetting`
   The error branch after `TaskSettingChain(prime, "")` can never run: an empty slug returns `primeOnlyChain(prime), nil` (`internal/hubgeom/tasksetting.go:26-28`). This is handling for a case the code's own guarantees rule out.
   - Fix: call `readBeamSetting(primeOnlyChain(prime), dobbyengine.GateHostKey)` and drop the branch.

**Tool calls**
1. grep of gateslot `OpenMaps`/`WholeEntries` and `GateHostValues` callers: needed to know whether `farm.enabled` is a leaf unit and whether `--host` is validated. My context lacked both.
2. Listing of `ConfigOpenMaps` and the farmserve scheduler's priority and grant sites: needed to know how the farm orders its queue, to judge whether skipping lower-priority queued requests is right.
3. Read of `farmserve/scheduler.go` `request` and `grantHeads`: needed to confirm priority insertion and head-of-line granting.

I created no throwaway repositories.
