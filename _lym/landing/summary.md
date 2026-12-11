# Give the orch every full-level call in the autonomy table it reads

At `beam.autonomy` full the orch still asked the operator to move tasks, change capacity keys and add heddle rules,
and it left notes unbundled and drafts unreleased where the autonomy module told it to act.
The orch role and the board-policy skill said "only on the operator's go-ahead" with no level,
while the overview said the orch at full never stops to ask; the orch met both and took the stricter one.
The operator's decisions: only the operator sets the level, by hand, and at full the orch decides every cell of the table itself,
reporting afterwards where the table says so.

## What changes

**The settlement table (`internal/stopclass`).**
The action rows already decide per level who takes each step; they now cover every kind of decision the orch meets:

- At `full`, the orch takes the rows the table left to the operator:
  cancel a run, move a task in the queue, make a project or set profile `wide`, set the triage keys, set a hub-wide key.
- New rows, each `operator` at `off` and `halts` and the orch at `full`:
  the orch's own triage of notes, removing or merging notes, capacity keys (`beam.max_runs`, `beam.gate_host`, a tier's farm),
  heddle entries, `lym area deploy`, `lym adopt`, work in another hub, and the orch starting an intake.
- A row may mark its orch cells as reported; such a cell renders `orch, reports`, and the orch reports the step afterwards.
  Every cell the orch gains at `full` is reported, as are a scope note and a draft release.
- Setting `beam.autonomy`, giving an entry a profile or project that sets it, and ending a pull request's review stay the operator's at every level.

`Decide` is unchanged for every row Go asks, so no Go branch changes behaviour; the rows that changed are read only by the orch.

**`lym beam autonomy` (`internal/beamcli`).**
A new read-only verb prints the worktree's level, read as a run reads it, beside the rendered action rows.
It runs from the prime, a beam or a task worktree.
The renderer that names each config key in full moves here from a test file of `internal/orchengine`,
whose import allowlist bars the packages that own those keys, and the overview test moves with it.
`stopclass.RenderActions` is now reached from `main`, so its allowlist entries in the test-only-code guard go.

**The orch role, its role files, board-policy and the board skill.**
The orch role gains a section on its level and the table:
run `lym beam autonomy` when a session starts and before a step the role leaves to the operator;
a rule that leaves a step to the operator holds at `off` and `halts`, and at `full` gives way to the table;
`orch` cells are the orch's, `orch, reports` cells are reported in its pane, `operator` cells stay the operator's.
Each operator-only rule in the role, the triage, intake and beam role files, board-policy and the `ly:board` skill now names those levels.

**Docs and patterns.**
The overview's Autonomy section states the full level and the operator's sole hold on the level, and its table block is re-rendered.
`PATTERN-autonomy-table` gains the rule that no prose restates a cell and every operator-only rule names its levels;
`PATTERN-autonomy-module` now has the orch take a non-module item as the table gives it, not as at `off`.

## Design decisions

- The record asks that the orch prompt state the hub's current level.
  `PATTERN-autonomy-module` holds the orch's prompt the same at every level, and a level rendered into the prompt goes stale when the operator clicks the toggle.
  The constraint wins: the prompt stays static and points at `lym beam autonomy`, which reads the level when it runs.
- `PATTERN-landing` keeps a pull request's review on the operator's word whatever the autonomy, so that row stays `operator` at `full`.
- A step no row covers is taken as at `off`, so a gap in the table fails toward the operator.
- The intake row names only the start of the intake agent, the one intake verb the orch runs; the agent alone imports and closes issues.
- The race where a review escalation reaches the orch after its round was accepted, so `circling accept` refuses with "not awaiting",
  is outside the table and is filed as its own note.

## Tests

`TestDecide_ActionRows` pins each new and changed row at every level and unread.
`TestOverviewAutonomyTable_MatchesTheRenderer`, now in `internal/beamcli`, keeps the overview's block equal to the verb's rendering.

## Merge danger

**Door:** two-way
**Blast radius:** orch
