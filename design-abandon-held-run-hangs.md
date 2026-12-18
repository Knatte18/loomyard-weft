# Ending a run held at a writer question hangs

`abandon-held-run-hangs` · Task · bug, fabric, batten · draft

Depends on: [`autonomy-two-levels`](design-autonomy-two-levels.md), [`board-triage-start-verb`](design-board-triage-start-verb.md), [`hubforge-pair-templates`](design-hubforge-pair-templates.md)

## Seen

A darn run stood at Darn-Write with its writer idle, waiting for the parent's answer to a marked question.
`lym tender pause <slug>` reported the writer `already_idle` and the run paused, yet `lym loom status` still read `held running` at Darn-Write.
`lym fabric remove <slug>` then hung, past 60 s, waiting for the driver to go quiet, which never came.
Only after the writer's claude process was ended by hand did `fabric remove` finish, in seconds, ending the driver itself.
It left the batten run standing, and `lym batten cancel <slug> --remove` hung past 25 s as well.
The board entry stays claimed as `halted · Darn-Write`, so `lym board remove` refuses it.

## Idea

Abandoning a run must finish in seconds whatever row it stands at:
a paused run, or one whose agent is idle at a question, counts as quiet for `fabric remove`,
and `batten cancel` ends the run's processes itself rather than waiting on them.
