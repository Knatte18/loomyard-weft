# Run Finalize over the whole tree again

`finalize-whole-tree-again` · Task · enhancement, landing, gate

Depends on: [`writer-gate-runs-guards`](design-writer-gate-runs-guards.md), [`finalize-recurring-flakes`](design-finalize-recurring-flakes.md)

## Seen

Commit 5199821a0 narrowed Finalize's landing gate to the packages the change reaches from its merge base and their dependents, at every tier,
and moved the whole-tree run to the periodic board-tidy upkeep.

## Operator decision (2026-12-11)

Finalize runs every tier over the whole tree at each landing, as before 5199821a0.
What a change impacts is hard to know, so the last step runs everything;
a failure the reach analysis misses must stop the landing, not surface later on main.

## Change

Revert the narrowing of 5199821a0 in `internal/landingshed`, `internal/gatecli`, `internal/gatecore`, `internal/gateslot`, `internal/verifytree` and the patterns it changed,
so Finalize's tiers 1 and 2 run over the whole tree again, with tier 0's narrowing as it stood before.
Keep the board-tidy run's upkeep step only where it does not stand in for the landing gate; drop what was added as that stand-in.
Work done on top of 5199821a0 since it landed stays; resolve each conflict in favour of it.
