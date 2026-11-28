# Read the Septim gate farm study and decide each mode

`septim-farm-followup` · Note · research, gate

## Seen

The Septim gate farm study has landed (`14bd8324e`): `docs/research/gate/septim-farm-study.md`.
It finds both modes realistic, recommends building the stored mode after a hand measurement, and waiting with the ephemeral mode.
Septim's speed against Neve is unmeasured, and it decides whether either mode is worth building.

## Idea

The operator reads the study and settles, for each mode, whether it is built.
The decision so far, in `remote-gate-farm`, is the ephemeral mode alone; this note keeps the study's open points in view:
whether the guarantee is enough given Windows paging and hibernation, whether a kept RAM cache counts as stored,
and whether a dependency-only cache copied into RAM per run is fast enough.
