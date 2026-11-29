# Read the Septim gate farm study and decide each mode

`septim-farm-followup` · Note · research, gate

## Seen

The Septim gate farm study has landed (`14bd8324e`): `docs/research/gate/septim-farm-study.md`.
It finds both modes realistic, recommends building the stored mode after a hand measurement, and waiting with the ephemeral mode.
The measurement has landed too (`37f70891c`): `docs/research/gate/septim-gate-measure.md`.
It finds running `tier1` and `tier2` on Septim worth building, with WSL2 on NAT networking.
It does not show how much faster Septim is core for core, and did not measure a changed tree on a warm cache.

## Idea

The operator reads the study and settles, for each mode, whether it is built.
The decision so far, in `remote-gate-farm`, is the ephemeral mode alone; this note keeps the study's open points in view:
whether the guarantee is enough given Windows paging and hibernation, whether a kept RAM cache counts as stored,
and whether a dependency-only cache copied into RAM per run is fast enough.
