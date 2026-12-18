# Autonomy

This is the root's table as read on the machine the README names.
A beam's own overrides show in `lym beam autonomy` run in that beam.
An override of a cell is set under the config key `beam.autonomy_cells`,
in the root's file for the root and in a beam's own file for that beam.

| Row | Action | off | halts | full | Enforcement |
| --- | --- | --- | --- | --- | --- |
| `resume` | resume a halted run, rule a circling stop, run a goto | operator | orch, reports | orch, reports | text: contracts/orchrole/orch-role.md |
| `decision-add` | record a design choice with `lym loom decision add` | operator | orch | orch | text: contracts/orchrole/orch-role.md |
| `design-question` | answer an agent's design question | operator | orch, reports | orch, reports | text: contracts/orchrole/orch-role.md |
| `accept-clean` | accept a review round with no open BLOCKING finding and a green gate | operator | orch | orch | text: contracts/orchrole/orch-role.md |
| `accept-held` | accept a review round over an open BLOCKING finding, a red gate or an input that could not be read | operator | orch, reports | orch, reports | text: contracts/orchrole/orch-role.md |
| `budget-accept` | the arbiter accepts a review round past its spent budget | none | lym | none | code |
| `blocking-escalate` | hand a round past its spent budget with an open BLOCKING finding, a red gate or an unreadable input to the run's parent instead of accepting it | none | none | lym | code |
| `scope-note` | file a scope change as a board note and let the run finish | operator | orch, reports | orch, reports | text: contracts/orchrole/orch-role.md |
| `cancel` | give a run up with `lym batten cancel` | operator | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `hold` | hold a run with `lym tender pause --hold` | orch | orch | orch | text: contracts/orchrole/orch-role.md |
| `darn-from-triage` | hand triaged notes to the triage agent, to bundle into a darn task | operator | operator | lym | text: contracts/orchrole/role-triage.md |
| `darn-from-note` | hand a note triage did not take to the triage agent, to bundle into a darn task | operator | operator | lym | text: contracts/orchrole/role-triage.md |
| `release-draft` | release a draft task the autonomy module offers or a triage line asks to release, when its body records no operator hold and it carries no `feature` label; a triage agent that takes the line releases the tasks it makes itself | operator | operator | orch, reports | text: internal/heddleengine/board-policy.md |
| `file-recurring` | file and release the task a recurring note owes its period | lym | lym | lym | code |
| `queue-move` | move a task in the start queue | operator | orch, reports | orch, reports | text: contracts/orchrole/orch-role.md |
| `promote-sketch` | promote a motif run's Sketch to its raddle run | operator | orch | orch | text: contracts/orchrole/orch-role.md |
| `discussion` | run a Discussion with no operator interview; motif.discussion.interactive decides at the level off | setting: motif.discussion.interactive | lym | lym | code |
| `raddle-proposal` | approve a raddle proposal at Raddle-Write, which files it; loom.raddle.auto_approve decides at the level off | setting: loom.raddle.auto_approve | orch | orch | text: contracts/orchrole/orch-role.md |
| `motif-from-note` | hand a note the rule set makes a motif task to the triage agent, as a task of its own | operator | operator | lym | text: contracts/orchrole/role-triage.md |
| `task-from-note` | the orch triages notes itself: bundles notes into a draft task, promotes a note to one, or sets `triage_skip` on a note; a `feature` note is the `feature-note` row's | operator | operator | orch, reports | text: contracts/orchrole/role-triage.md |
| `feature-note` | make a task of a `feature` note, by triage or by hand, or release a draft task labelled `feature` | operator | operator | operator | text: internal/heddleengine/board-policy.md |
| `research-note` | promote a `research` note whose `depends_on` names no open entry to a task, and release that task | operator | operator | orch, reports | text: internal/heddleengine/board-policy.md |
| `note-remove-merge` | remove a note, or merge notes into one entry | operator | operator | orch, reports | text: internal/heddleengine/board-policy.md |
| `project-or-wide` | make a project, or set profile `wide` | operator | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `profile-or-project` | give an entry, when making it or later, a profile or a project, or take it out of a project, whose block or project chain sets beam.autonomy | operator | operator | operator | text: contracts/orchrole/orch-role.md |
| `profile-triage-keys` | give an entry, when making it or later, a profile or a project, or take it out of a project, whose block or project chain sets beam.triage_cadence, beam.triage_types, beam.triage_quiet_min, beam.triage_batch_min or beam.triage_batch_count | operator | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `set-autonomy` | set beam.autonomy in a worktree's beam.yaml or a task's `run_settings`, or beam.autonomy_cells in a beam's or the prime's beam.yaml | operator | operator | operator | text: contracts/orchrole/orch-role.md |
| `set-triage-keys` | set beam.triage_cadence, beam.triage_types, beam.triage_quiet_min, beam.triage_batch_min or beam.triage_batch_count, in a worktree's beam.yaml or a task's `run_settings`, or beam.orch_wake_batched or beam.report_batch_min in a worktree's beam.yaml | operator | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `set-other-key` | set any other per-worktree config key or `run_settings` key | operator | orch | orch | text: contracts/orchrole/orch-role.md |
| `set-capacity` | set a capacity key, such as beam.max_runs or beam.gate_host | operator | orch, reports | orch, reports | text: contracts/orchrole/orch-role.md |
| `set-hub-wide-key` | set any other hub-wide config key | operator | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `heddle-rule` | set or remove a heddle instruction entry | operator | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `end-review` | end a pull request's review, or land a beam | operator | operator | operator | text: contracts/orchrole/role-beams.md |
| `adopt` | take runs over from another machine with `lym adopt`, never `--take-hold` | operator | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `other-hub` | set up another hub, write its board, or ask its orch by mail to start work | operator | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `orch-choice` | pick among the options the orch would put to the operator, such as the design of a fix for a finding of its own or the task to file for it, where an option another row covers keeps that row's cell, and take a step no other row covers; never a step that needs the operator's terminal or hands, such as `lym tenter approve`, the release of a task that runs in the operator's own pane, or a choice that widens what an agent may reach, such as a grant or a weaker start guard | operator | operator | orch, reports | text: contracts/orchrole/orch-role.md |
| `chase` | chase the orch over an unsettled stall | none | lym | lym | code |
| `knock-off` | post a stall still standing after its second chase to Slack as a knock-off | none | none | lym | code |
| `intake` | list the hub's open issues and start the intake agent on a timer | none | none | lym | code |
| `intake-by-orch` | the orch starts the intake agent over the hub's open issues | operator | operator | orch, reports | text: contracts/orchrole/role-intake.md |
| `vet-issue` | vet an issue an account the hub does not trust wrote to, which lets intake import it, or set board.intake_trusted_logins, which trusts an account | operator | operator | operator | text: contracts/orchrole/role-intake.md |
| `drift-judge` | a Drift judge rules with the run's parent and never an operator interview; drift.judge_ask_parent decides at the level off | setting: drift.judge_ask_parent | lym | lym | code |
| `beam-drained` | post `[beam drained]` to the orch once a beam's work is done | none | lym | lym | code |
| `orch-wake` | deliver a run event of a batchable class to the orch: at once, or in the batched report when beam.orch_wake_batched lists its class | orch | orch | setting: beam.orch_wake_batched | code |
| `arbiter-ruling` | the arbiter rules a decision finding the record does not settle, after the scope closed | none | none | lym | code |
| `hard-cap-extend` | grant one extra review round at the hard cap with an open BLOCKING finding | none | none | lym | code |
| `tackler-hand-back` | the arbiter takes a tackler's hand-back before the orch: it records its call and resumes the run, or hands the stop on | none | none | lym | code |
| `landing-rerun` | re-run a landing halted on transient failures only | none | none | lym | code |
| `nudge-await` | nudge the agent holding an idle or overrun row through creel and read its reply, before a piecer or the orch takes the stall | none | none | lym | code |
| `piecer-start` | start a cold piecer for a run notice or a chase in place of the orch's wake; what it cannot settle goes on to the orch | none | none | lym | code |
| `piecer-resume` | a piecer resumes a run with `lym loom resume` | none | none | lym | code |
| `piecer-respawn` | a piecer brings a dead driver back with `lym loom start`, or a session stalled on an API error with `lym tender revive` | none | none | lym | code |
| `piecer-nudge` | a piecer nudges an agent of a run through creel | none | none | lym | code |
| `piecer-goto` | a piecer moves a run back onto a row with `lym loom goto` | none | none | lym | code |
| `piecer-hold` | a piecer holds a run with `lym tender pause --hold` | none | none | lym | code |
| `triage-agent-start` | start a cold triage agent for a `[dobby triage]` line in place of the orch; what it cannot settle goes on to the orch | none | none | lym | code |
| `triage-agent-darn` | a triage agent makes darn or motif tasks from its line's notes, a note waiting on a task included; where the `release-draft` row gives the release, it sets each task's `depends_on` and releases it, bar a `feature` task | none | none | lym | code |
| `triage-agent-skip` | a triage agent sets `triage_skip` with its reason on a note of its line | none | none | lym | code |
| `autonomy-route` | route a run's post or a dobby line to the autonomy module of the run's dobby, which mails the orch the item's instruction | none | lym | lym | code |
| `tidy-remove-note` | the board-tidy agent removes a note whose work a landed task's commit already did, with a why naming the commit | operator | operator | lym | text: internal/heddleengine/board-policy.md |
| `held-round-hold` | hold a run with `lym tender pause --hold` over a round no accept or continue passes, or a halt that reads `settle: operator` | none | none | lym | code |
| `answerer-start` | start a cold answerer for a run agent's question in place of the orch; it answers within the run's records or hands the question on to the orch | none | none | lym | code |

