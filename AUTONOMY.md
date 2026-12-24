# Autonomy

This is the root's table as read on the machine the README names.
A beam's own overrides show in `lym beam autonomy` run in that beam.
An override of a cell is set under the config key `beam.autonomy_cells`,
in the root's file for the root and in a beam's own file for that beam.

| Row | Action | halts | full | Enforcement |
| --- | --- | --- | --- | --- |
| `cancel` | give a run up with `lym batten cancel` | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `note-to-task` | carry a triage line's notes to tasks: start the triage agent, which bundles them into darn or motif tasks and skips notes with a reason, and mail the orch what it hands on, with the instruction that gives the orch that step; the orch bundles, promotes or skips a note this row covers only on such a mail; a `feature` note is the `feature-note` row's | operator | module | code |
| `release-draft` | release a draft task the autonomy module offers or a triage line asks to release, when its body records no operator hold and it carries no `feature` label, or a draft action whose script does not leave the release to the operator; a triage agent that takes the line releases the tasks it makes itself | operator | orch, reports | text: contracts/specs/board-policy-operator-word-spec.md |
| `queue-move` | move a task in the start queue | orch, reports | orch, reports | text: contracts/orchrole/orch-role.md |
| `feature-note` | make a task of a `feature` note, by triage or by hand, or release a draft task labelled `feature` | operator | operator | text: contracts/specs/board-policy-tasks-spec.md |
| `research-note` | promote a `research` note whose `depends_on` names no open entry to a task, and release that task | operator | orch, reports | text: contracts/specs/board-policy-tasks-spec.md |
| `note-remove-merge` | remove a note or an action, or merge notes into one entry | operator | orch, reports | text: contracts/specs/board-policy-operator-word-spec.md |
| `tidy-remove-note` | remove a note the board-tidy agent reports as done by a landed task's commit, with a why naming the commit | operator | module | code |
| `project-or-wide` | make a project, or set profile `wide` | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `profile-or-project` | give an entry, when making it or later, a profile or a project, or take it out of a project, whose block or project chain sets beam.autonomy | operator | operator | text: contracts/orchrole/orch-role.md |
| `profile-triage-keys` | give an entry, when making it or later, a profile or a project, or take it out of a project, whose block or project chain sets beam.triage_cadence, beam.triage_types, beam.triage_quiet_min, beam.triage_batch_min or beam.triage_batch_count | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `set-autonomy` | set beam.autonomy in a worktree's beam.yaml or a task's `run_settings`, or beam.autonomy_cells in a beam's or the prime's beam.yaml | operator | operator | text: contracts/orchrole/orch-role.md |
| `set-triage-keys` | set beam.triage_cadence, beam.triage_types, beam.triage_quiet_min, beam.triage_batch_min or beam.triage_batch_count, in a worktree's beam.yaml or a task's `run_settings`, or beam.orch_wake_batched or beam.report_batch_min in a worktree's beam.yaml | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `set-other-key` | set any other per-worktree config key or `run_settings` key | orch | orch | text: contracts/orchrole/orch-role.md |
| `set-capacity` | set a capacity key, such as beam.max_runs or beam.gate_host | orch, reports | orch, reports | text: contracts/orchrole/orch-role.md |
| `set-hub-wide-key` | set any other hub-wide config key | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `set-action-script` | set or unset action.scripts, which names the scripts an action may run, or any other key of that module | operator | operator | text: contracts/orchrole/orch-role.md |
| `heddle-rule` | set or remove a heddle instruction entry | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `end-review` | end a pull request's review, or land a beam | operator | operator | text: contracts/orchrole/role-beams.md |
| `adopt` | take runs over from another machine with `lym adopt`, never `--take-hold` | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `other-hub` | set up another hub, write its board, or ask its orch by mail to start work | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `orch-choice` | pick among the options the orch would put to the operator, such as the design of a fix for a finding of its own or the task to file for it, where an option another row covers keeps that row's cell, and take a step no other row covers; never a step that needs the operator's terminal or hands, such as `lym peer join`, the release of a task that runs in the operator's own pane, or a choice that widens what an agent may reach, such as a grant or a weaker start guard | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `intake` | list the hub's open issues and start the intake agent on a timer | operator | operator (set in /home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/config/beam.yaml; shipped module) | code |
| `intake-by-orch` | the orch starts the intake agent over the hub's open issues | operator | orch, reports | text: contracts/orchrole/role-intake.md |
| `vet-issue` | vet an issue an account the hub does not trust wrote to, which lets intake import it, or set board.intake_trusted_logins, which trusts an account | operator | operator | text: contracts/specs/board-intake-spec.md |

