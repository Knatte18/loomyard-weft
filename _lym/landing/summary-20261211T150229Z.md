# Add beam.gate_host farm-first and show it in the README's Farm row

`beam.gate_host` takes a new value, `farm-first`, beside `auto`, `local` and `farm`, which keep their meaning.
Under `farm-first`, a tier run of tier1 or above goes to the farm whenever the farm has a free slot for it.
This machine's pool is the reserve.
The farm runs a full tier about three times as fast as this machine,
and keeping tier1 off this machine leaves its slots to tier0.

## Placement

- `gateslot.Placement` gains `FarmFirst`.
  `ChooseMachine` still computes both finishes.
  When `FarmFirst` is set and the farm's queue report shows as many free slots as the run asks for,
  with no hold and no request of the run's priority or above queued ahead,
  it picks the farm and sets `Choice.FarmFirst`.
  Otherwise the usual weighing decides, so a run never waits on a full farm while this machine is free.
- `weighMachines` in `internal/gatecli/farmchoice.go` sets `FarmFirst` only for a call whose host is `farm-first` and a tier above tier0.
  Tier0, and a tier the farm bars, such as one with `gate.tiers.<tier>.farm: false`, place as under `auto`.
- A run under `farm-first` that waits locally moves to the farm at the next once-a-second weighing that finds a free farm slot.
  The move ignores the move margin, and its line says the farm has free slots for it rather than quoting finishes.
- The run record's `ChoiceRecord` carries `farm_first: true` when farm-first decided the pick,
  so a run record and the report built from it show what placed the run.
- `beamsetting.GateHostValues`, the config validation, the template comment, `--host`'s help and the package docs list the new value.

## README Farm row

The hub settings table's Farm row read `on` or `off`.
It now reads `off` while `gate.farm.enabled` is false, and otherwise the root's `beam.gate_host`, such as `auto` or `farm-first`.
Like the beams' table, it shows where the value comes from: bold when the prime sets it, else italic with `default` or `machine`.
`hubgeom` reads the `off` source from the highest gate config layer that sets `gate.farm.enabled`.
It reads `beam.gate_host` through the root's per-task chain.
`beam.gate_host` joins `BoardSettingKeys`, so a write to it re-renders the board.

## Design decisions

- `--host farm-first` is accepted too, since `--host` takes every value of `beam.gate_host`.
- A tier run that a farm bar keeps here under `farm-first` stays silent about it, as under `auto`.
  The bar line still prints only for `farm`, `--host farm` and the upkeep key.
- `auto`, `local`, `farm`, a pinned `--host` and the bars in `farmBar` are unchanged.

## Tests

- `TestChooseMachine` gains `farm-first` rows. A free farm slot wins over faster local medians, and a run waiting locally moves once a farm slot is free.
  A full farm, a request queued ahead and a farm hold each fall back to the weighing.
- `TestPlacementRecord_KeepsTheInputsThatDecideThePick` checks that the record carries `farm_first`.
- `TestRenderToDisk_ShowsTheHubSettingsRows`, renamed from the intake-row test, covers the Farm row in several states:
  `off` by default, `off` set on this machine, the root's `farm-first`, the template's `auto`, and not read.
- `TestBeamModes` now expects the enabled farm to read as the root's `beam.gate_host`, `farm-first`, set by the root.
- The beam config test loads `gate_host: farm-first` and checks the refusal's list of values.

## Merge danger

**Door:** two-way
**Blast radius:** gate
