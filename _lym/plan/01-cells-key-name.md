# Card 1 — cells-key-name

**Create:**
- `plan:internal/beamsetting#AutonomyCellsKey` -> `const AutonomyCellsKey = "autonomy_cells"`

**Intent:**
Declare the name of the beam key that holds the settlement table's cell overrides, `beam.autonomy_cells`, once in `internal/beamsetting`, so every later card takes the name from here (PATTERN-code-conventions, PATTERN-config-key-names).
It goes in a const block of its own: the worktree-wide key of the cell overrides, read from the tracked beam.yaml of each beam on a task's chain and from the prime's Bolt beam.yaml, never from a board entry's `run_settings`.
It does not join `TaskKeys`: it is no per-task setting and has a lookup of its own (D8).
The package comment at the top of `beamsetting.go` gains one sentence naming `beam.autonomy_cells` beside the two batched-report keys.
A constant carries no behavior, so the card adds no test.
