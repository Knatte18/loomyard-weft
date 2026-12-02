# A gate tier can stay off the farm

A gate tier now takes a `farm` key.
`gate.tiers.<tier>.farm: false` keeps that tier's runs on the calling machine whatever `beam.gate_host` says,
while a call's own `--host farm` still sends them to the farm.
The key defaults to true, so a hub that sets nothing routes as before.

Small tiers gain nothing on the farm: the median tier0 run took 4 s here and 13 s on the farm,
and the median tier1 run took 15 s here and 13 s on the farm, 2 s of it transfer.
A tier1 package that reads the machine's Claude account registry, such as `internal/battencli`, also fails on the farm, whose user registers no account.
Before this change no gate setting could keep one tier local:
the farm route sent every `go-json` tier without a shared build or memory cap.

## Changes

- `internal/gateslot`: `Tier.NoFarm`, decoded from `farm: false`; the config template documents the key.
- `internal/gatecli`: `farmRoute` turns a `NoFarm` tier away unless the call's `--host` is `farm`.
  A `beam.gate_host: farm` setting alone does not send it, since the setting is what the key overrides.

## Design decisions

- Only the call's own `--host farm` overrides the key; `beam.gate_host: farm` does not.
- The hub's own setting of `farm: false` on tier0 and tier1 is a hub config write, not part of this repository's diff.
  It is made with `lym config gate --set tiers.tier0.farm=false` and `--set tiers.tier1.farm=false` once a binary with this change is installed.

## Tests

- `TestFarmRoute` gains rows for a tier kept off the farm: it stays local under `auto` and under a `farm` setting, and goes under `--host farm`.
- `TestLoadConfig`'s every-key row sets `farm: false` and expects `NoFarm`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
