---
round: 2
exclude_lenses: []
focus:
  - "D3's settlement table in decision-record.md: for every row, check that each verdict (operator, orch, lym, none) at each level maps to one Go behaviour at every site that asks the table, without the site comparing levels. Check that no orch-alone cell lets the orch raise a level (beam.autonomy in a worktree's beam.yaml or a task's run_settings) or take a permission it lacks today, and that every cell stating an orch-alone edge also states its bound."
  - "D3 and D4 unread-level rule: check that an unread level reads as the most restrictive column of each row, so no row fails open to the orch."
  - "D8's trigger list, covered set and held rules, against today's triage in internal/dobbyengine/triage.go: check that a due note, a note whose chain did not read at a tick, and a note that reaches the board after a later tick each behave as today's code does and none is held for good."
  - "D7 and D9 note ownership: check that every note, held or covered, at every autonomy level, has an owner (a proposal line or the orch's sweep), and that the beam's triage post goes only to its own worktree's orch."
  - "D1 and D2 rename migration, against the unattended precedent in internal/hubreconcile/reinterpret.go and internal/configreg/configreg.go: check that every store (hub base file, worktree beam.yaml, board run_settings, run profiles, machine-local beam.yaml) is rewritten, and that the mail counts and acceptance criteria match."
  - "D6's list-valued beam.triage_types: check that the record states how it is held in a layer and in run_settings and how the per-task lookup reads it."
---

All four lenses ran in round 1 and each carries at least one MEDIUM or worse finding, so none is excluded.
