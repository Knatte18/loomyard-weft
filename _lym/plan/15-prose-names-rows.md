# Card 15 — prose-names-rows

**Edit:**
- `contracts/orchrole/orch-role.md`
- `contracts/orchrole/role-run-calls.md`
- `contracts/orchrole/role-intake.md`
- `contracts/orchrole/role-beams.md`
- `contracts/orchrole/role-triage.md`
- `internal/heddleengine/board-policy.md`
- `contracts/stencils/autonomy/autonomy-kind-run-notice.md`
- `contracts/stencils/autonomy/autonomy-kind-chase.md`

**After:**
- `5-drop-slack-operator-only`
- `10-row-enforcement`

**Intent:**
The orch's role, the board-policy skill and the autonomy stencils name table rows by id and never the levels a step holds at, and no step has the orch change the level (D1, D3, D10).

`orch-role.md`.
The section "Your level and the autonomy table" says: look the row up in `lym beam autonomy`, and act on its cell at the level printed; a cell reading `orch` is yours, `orch, reports` is yours and once taken you report it in one pane line, the step, its entry and its why, never opening with `[operator]` and never posted to Slack as a post of its own (D3);
a cell reading `operator` is the operator's, and `held` holds the run with its `[operator] held` line; a step no row covers is taken as the `operator` cell.
It drops "names the levels it holds at, `off` and `halts`. At `full` it gives way to the table".
It says the role text is the same at every level and under every override, so an override reaches you at your next read of `lym beam autonomy`.
"Only the operator sets the level: never set `beam.autonomy` yourself" also names `beam.autonomy_cells`.
Each rule that leaves a step to the operator names its row instead of `off`, `halts` or `full`: `other-hub` (line 23), `queue-move` (103), `cancel` (125), `adopt` (249, 251), the owner-check relay under `resume` (169), the release and start steps under `release-draft` and `task-from-note` (288), and the knock-off lines (196, 198) name the rows whose `operator` cell makes a knock-off.
It keeps every rule the table does not cover, and the `[operator]` opener only on knock-off lines.
The "Reaching Slack" section stays as card 5 leaves it.
Its rule for the operator's approval of a note says it covers making its task and releasing it (D2), and filing a follow-up note is `scope-note`, now the orch's at `halts`.

`role-run-calls.md`: the step at lines 72-74 that drops a task to `halts` in its local layer around an accept goes (D1), replaced by: an accept over an open BLOCKING finding follows the `accept-held` row; where it reads held, hold the run and post the `[operator] held` line, as the refusal's way forward names.
Line 68 names the `hard-cap-extend` row in place of "At `full`".

`role-intake.md`, `role-beams.md` and `role-triage.md`: each level-named step names its row: `intake-by-orch`; `project-or-wide` for line 11, making a beam, and `cancel` for line 90, the `lym batten cancel <slug> --remove` repair, with `end-review` kept only where a rule names a level; `darn-from-triage`, `darn-from-note`, `motif-from-note`, `task-from-note` and `project-or-wide`.
Each of these files and `board-policy.md` opens its rules with the same pointer: look the row up in `lym beam autonomy` and act on its cell at the level printed, which is the rule card 10's enforcement names.
`board-policy.md`'s "## Autonomy" section says the same and drops "holds at the levels `off` and `halts`. At `full` it gives way"; lines 27 and 32 name `task-from-note`, `release-draft` and `note-remove-merge`.
`role-slack.md` names no row once card 5 drops its level-named Slack lines, so this card leaves it.

The autonomy stencils `autonomy-kind-run-notice.md` and `autonomy-kind-chase.md` name the rows `adopt`, `scope-note` and `cancel` by id where they speak of "the adopt row", "the row for filing a scope change" and "the cancel row".

The search for level-named steps was `grep -n "\`off\`\|\`halts\`\|\`full\`\|full autonomy\|beam.autonomy"` over `contracts/orchrole/`, `internal/heddleengine/board-policy.md` and `contracts/stencils/autonomy/`.
`role-beams.md`'s `trail` and `off` landing modes are no autonomy levels and stay.
This is prose a review holds (D1, D10 acceptance), so the card adds no test.

**ImpactSummary:** prose in the orch role files, the board-policy skill and two autonomy stencils names table rows by id instead of levels; no Go code or test changes.
