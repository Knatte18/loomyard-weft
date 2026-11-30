# Finalize runs tier0 only over the packages the merged diff reaches

`finalize-tier0-merged-scope` · Note · enhancement, gate, landing

Depends on: [`darn-gate-time-cut`](design-darn-gate-time-cut.md)

## Seen

`docs/research/gate-cpu-study.md` (2026-11-30): `Finalize`'s tier0 runs all 217 packages, 104 s at the median, and `Finalize` held 31 of the 112 tier slot-hours of 11-26 to 11-30.
`darn-gate-time-cut` lets `Finalize` skip or narrow its gate only when the run's verify gates passed on the same tree and the parent did not move.

## Idea

When the parent moved, run `Finalize`'s tier0 only over the packages the merged change reaches: the run's diff together with what landed on the parent since the run forked, so a break between two landings that pass alone is still caught.
Keep the whole set for the upkeep gate.
This trades a check for time; the operator raised it on 2026-11-30 and decides it when promoting.
