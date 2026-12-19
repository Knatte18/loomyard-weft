# Decide on the findings of the whole-tree tier timing study

`bench-tier-time-b4678b-decisions` · Note · feature

Depends on: [`bench-tier-times-neve-septim`](design-bench-tier-times-neve-septim.md)

Report: `docs/research/bench-tier-times-neve-septim.md`.

Findings that ask for a decision:

1. **`lym gate report` cannot answer the question.**
   It gives no tier, wall or CPU seconds per run, so there is no tier 2 figure, no Neve CPU time
   and one earlier record to compare with.
   Decide whether it should list per-run figures, or whether a measurement may read the run records.
2. **Tier 1 on Neve took 217.9 s against 167.2 s on 2026-12-08**, on one run each, with 8 % more tests.
   Decide whether to repeat it on a quiet machine.
3. **The tier 1 call on Neve reported packages over their limits:**
   `internal/farmlive` 78.8 s and `internal/gatecli` 77.0 s against a 60 s budget,
   and `cmd/lym` 67.4 CPU seconds against a baseline of 17.2.
4. **Septim's load average cannot be read through `lym`.**
   Decide whether the farm should report it.
