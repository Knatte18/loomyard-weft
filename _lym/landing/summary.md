# gate: a tier's `farm: false` keeps its runs off the farm

A gate tier can now set `gate.tiers.<tier>.farm: false`.
Such a tier runs on the calling machine whatever `beam.gate_host` says.
A call whose own `--host` names the farm still sends it there.

Why: a farm run of a small tier gains nothing.
Median tier0 runs took 4 s on one machine and 13 s on the other; median tier1 runs took 15 s and 13 s, 2 s of it transfer.
A tier1 package that reads the machine's Claude account registry, such as `internal/battencli`, fails on the farm, whose user registers no account.
Until now `farmRoute` sent every `go-json` tier without a shared build or memory cap, and no setting kept one tier local.

## What changes

- `internal/gateslot/tiers.go`: `Tier` gains `NoFarm`, decoded from the optional `farm` key.
  An absent key or `farm: true` leaves it false, so existing configs route as before.
- `internal/gatecli/farmroute.go`: `farmRoute` adds one condition, `!run.tier.NoFarm || e.request.host == beamsetting.GateHostFarm`.
  `e.request.host` is the call's own `--host`, not the resolved `beam.gate_host`, so setting `beam.gate_host` to `farm` does not override `farm: false`.
- `internal/gateslot/template.yaml`, `internal/gateslot/doc.go` and `internal/gatecli/doc.go` document the key and the routing rule.
- Tests: `TestFarmRoute` covers a kept-off tier under the default host, under a setting that names the farm, and under a call whose `--host` names the farm.
  `TestLoadConfig` loads `farm: false` into `NoFarm`.

## Design decisions

- The key is per tier and has a default of `true`, matching how `carry: false` is spelled.
- The `--host farm` override reads the call's flag alone, so an operator can still force a one-off farm run of a kept-off tier.
- All other farm conditions still apply on top: an overlay flag, a temp checkout, `--copies`, a non-`go-json` counter, a shared build or a memory cap keep a run local as before.

## To check by hand

- This change adds the key but does not set it in this repository's own gate config.
  The intent is `farm: false` on tier0 and tier1, so only tier2 and above go to the farm.
  Set it with `lym config gate --set tiers.tier0.farm=false` and `lym config gate --set tiers.tier1.farm=false`, then confirm a tier1 run stays local with `beam.gate_host` at `farm`.
- Run `TestFarmRoute` in `internal/gatecli` and `TestLoadConfig` in `internal/gateslot`; no run of the new cases is recorded.

## Merge danger

**Door:** two-way
**Blast radius:** gate
