# One autonomy table the orch reads at its level, with full meaning full

At `beam.autonomy: full` the orch still stopped to ask the operator before moving a task in the queue,
changing capacity keys, adding a heddle rule, bundling triaged notes into tasks and releasing offered drafts.
The orch role and the board-policy skill said those steps wait for the operator's go-ahead at every level,
while `docs/overview.md` and the autonomy module's forwards said the orch at `full` never stops to ask.
The orch met two rule sets that disagreed and took the stricter one.

This change makes `stopclass`'s settlement table the one answer to what each level lets the orch decide,
gives the orch a verb to read it at the level in force, and levels every operator-only rule the orch reads.

## What changes

- **`lym beam autonomy`** (new, `internal/beamcli/autonomytable.go`) prints the worktree's `beam.autonomy` level,
  whether it read, and the settlement table's action rows as one markdown table.
  It writes nothing, and runs from the prime or a beam.
  A level that did not read prints `off` with `read: false`.
- **Table rows** in `internal/stopclass/actions.go`:
  - New rows: the orch's own triage of notes (bundle, promote, `triage_skip`); removing or merging notes;
    capacity keys (`beam.max_runs`, `beam.gate_host`); heddle instruction entries; `lym area deploy`;
    `lym adopt` (never `--take-hold`); setting up or writing to another hub; the orch starting intake.
  - The profile-or-project row splits in two: one whose chain sets `beam.autonomy` stays `operator` at every level,
    and one whose chain sets a triage key goes to the orch at `full`.
  - At `full`, the cancel, queue-move, project-or-wide, triage-key and other hub-wide key rows move from `operator` to `orch, reports`.
  - The scope-note and release-draft rows already read `orch` at `full`; they now read `orch, reports`.
  - The capacity row reads `orch` at `halts` too.
  - Setting `beam.autonomy` and ending a pull request's review or landing a beam stay `operator` at every level.
- **`orch, reports` cells.** A row may mark its orch cells as reported (`actionRow.reports`).
  `RenderActions` prints such a cell as `orch, reports`: the orch takes the step and then reports it in its pane.
  `Decide` still returns `VerdictOrch`, so no Go branch changes.
- **Levelled prose.** The rules in `contracts/orchrole/` and `internal/heddleengine/board-policy.md` that kept the orch from acting at `full`
  (making, releasing and moving tasks, triage, intake, cancel, adopt, owner halts, beams and other hubs) now name `off` and `halts`,
  and at `full` give way to the table; the rules still unlevelled are listed under Check by hand.
  The board skill, `lym board queue`'s help and its refusal, and the glossary say the same.
  The orch role gains a section on reading its level and the table, and on what each cell kind asks of it.
- **Module stencils.** The run-notice and chase instructions count an owner halt or takeover, a scope change and giving a run up as knock-offs
  only where the adopt, scope-note or cancel row reads `operator` at the printed level.
  The triage instruction now has a note that needs a project or profile `wide` given one and reported, instead of left as a note.
- **Docs.** The overview's Autonomy section states that only the operator sets the level, and its rendered table block is regenerated.
  `PATTERN-autonomy-table` gains the rule that role and skill prose restates no cell and names the levels a rule holds at.

## Design decisions

- **The prompt stays level-free.** The orch role carries no level and no copy of the table; it points at `lym beam autonomy`,
  which the orch runs at session start and before any step the role leaves to the operator.
  A level the operator changes by hand reaches the orch at its next read, and no rendered prompt goes stale.
- **The renderer moved into production.** `AutonomyTable` lived in `internal/orchengine`'s test file;
  it is now `autonomyTable` in `internal/beamcli`, and the overview's copy is pinned against it by `TestOverviewAutonomyTable_MatchesTheRenderer`, moved alongside.
  `stopclass.RenderActions` and its helpers leave the test-only-code allow list in `cmd/lym/testonlycode_linux_test.go`.
- **Accepting a review round over an open BLOCKING finding stays `held` at `full`.**
  A held round is a knock-off, which the overview already says is the only thing that reaches the operator at `full`;
  whether it should go to the orch is filed as the follow-up note `autonomy-levels-followup-952e81`.
- **A step no row covers is taken as at `off`.**

## Check by hand

- `internal/stopclass/actions.go#ActionAcceptHeld`: the row reads `held` at `full`, so a review round over an open BLOCKING finding still stops for the operator at `full`.
  Confirm that exception to "full is full" is acceptable until the follow-up note settles it.
- `contracts/stencils/autonomy/autonomy-kind-run-notice.md` and `autonomy-kind-chase.md`: the module's knock-off classes must not contradict the adopt, cancel and scope-note cells at `full`.
  Read them against the overview's table; no test pins these lines.
- A gate farm key is hub-wide and fits both "set a capacity key, such as …" (`orch, reports` at `halts`)
  and "set any other hub-wide config key" (`operator` at `halts`), since the capacity row names examples only.
- At `halts` the capacity row asks a report that the per-worktree key row, which also covers `beam.max_runs`, does not.
- Unlevelled operator-only rules remain on lines this change did not touch:
  `contracts/orchrole/orch-role.md` on the lane, on `parked`, and on resuming after a hand pass;
  and run-agent texts that give "only the operator decides what becomes a task" as a reason
  (`contracts/stencils/loom/loom-template-discussion.md`, `loom-template-plan.md`, `loom-rubric-discussion-review.md`, `loom-rubric-plan-review.md`,
  `contracts/stencils/darn/darn-template-write.md`, `internal/boardengine/taskguard.go`, `internal/boardengine/intakeguard.go`).
  Their rule holds for a run agent at every level, but the reason is false at `full`.
- The beam group's own help in `internal/beamcli/cli.go` omits `autonomy` from its Short and from its sentence on where each verb runs.
- Not addressed here: a review escalation forwarded to the orch after the round was already accepted, which makes `circling accept` refuse with "not awaiting".

## Merge danger

**Door:** two-way
**Blast radius:** orch
