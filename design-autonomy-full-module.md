# Make full autonomy a module that works through lym verbs

`autonomy-full-module` · Note · feature, dobby, orch, arbiter, shed

Depends on: [`triage-full-releases`](design-triage-full-releases.md)

## Seen

`lym beam autonomy` prints one table of many rows, each with a cell per level `off`, `halts` and `full`.
The table mixes two questions:
who may take a step, the operator or the orch, and whether a mechanism runs at all, `none` or `lym`.
The rows from a note to a released task, `task-from-note`, `darn-from-triage`, `darn-from-note`,
`triage-agent-darn` and `release-draft`, describe one path from five sides, and none says who carries it end to end.
About half the rows are kept only by the orch's role text; the rest are level branches in many packages,
among them `dobbyengine` (triage, intake, piecer), `arbiterstop`, `loomcli` (circling and the settings lookup) and `driftengine`.
No one place shows what `full` does.
Some cells fit no level's idea: `budget-accept` is on at `halts` and off at `full`,
and run repair such as the piecer, the answerer, `arbiter-ruling` and `tackler-hand-back` runs at `full` only.

## Decided by the operator

- The run machinery is core and stays outside any autonomy module:
  circling, the arbiter, the piecer, the tackler and their kin run whatever the level.
- Only `full` is a module:
  a plain Go module that is wired in when `full` is on, while everything else runs as normal.
  It works only through `lym` verbs, such as reading the board, intake, starting the triage agent, promote and release.
  It mails the orch by creel when it needs orch work done.
- The operator hardly ever runs at `off`.

## Idea

- Core: every mechanism of a run runs at every level, under its own settings, with no autonomy branch.
- The orch settles a run's stops in the operator's place as one rule, in place of the run-level rows.
- The full module owns the board path from note to released task, intake and board tidying, end to end.
  With the module off, those steps wait for the operator.
- The dobby's stall watch (`dobbyengine/runstall.go`) and its nudge are core and fire at every level:
  an agent idle with no recorded wait, a gate hold or verify past budget, a row past its usual time.
  The full module decides only what follows a stall that stands: a piecer, or a creel post to the orch.
- Runs still stand stalled with no one acting on them, so the stall watch has holes.
  The run reads the hub's events for runs that stood still past the watch's bound with no nudge, chase or piecer,
  and closes the holes it finds as part of this change.
- Discussion settles:
  - whether `off` stays as a level;
  - which rows remain, and which become core settings;
  - how the module learns when to act, such as board events or a tick;
  - how a hub at `off` or `halts` today is carried across.
- The change description shows the table before and after.
