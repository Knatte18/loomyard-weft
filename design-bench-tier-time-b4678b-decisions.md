# Decide on the findings of the whole-tree tier timing study

`bench-tier-time-b4678b-decisions` · Note · feature

Report: `docs/research/bench-tier-times-neve-septim.md`.

Findings that ask for a decision:

1. **`lym gate report` cannot answer the question.**
   It gives no tier, wall or CPU seconds per run, so there is no tier 2 figure, no Neve CPU time
   and one earlier record to compare with.
   Decide whether it should list per-run figures.
   Reading the run records instead is ruled out since `98be4f72a`, which forbids a session to read lym's record files in place of the verb.
2. **Tier 1 on Neve took 217.9 s against 167.2 s on 2026-12-08**, on one run each, with 8 % more tests.
   Decide whether to repeat it on a quiet machine.
3. **The tier 1 call on Neve reported packages over their limits:**
   `internal/farmlive` 78.8 s and `internal/gatecli` 77.0 s against a 60 s budget,
   and `cmd/lym` 67.4 CPU seconds against a baseline of 17.2.
   The `internal/farmlive` figure predates `d86250301`, which replaced its tests' fixed waits with event waits.
4. **Septim's load average cannot be read through `lym`.**
   Decide whether the farm should report it.
