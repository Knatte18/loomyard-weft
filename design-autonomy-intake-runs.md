# Autonomy takes in new GitHub issues and runs them, so findings do not wait for the operator

`autonomy-intake-runs` · Note · feature, board, orch, dobby

## Seen

Runs file their findings as GitHub issues on the hub repository, and runs and other agents file notes on the board, such as bugs.
Nobody takes either in unless the operator acts, so under autonomy they lie until morning.
The orch runs intake only when the operator asks (operator, 2026-11-28).

## Operator decision (2026-11-28): autonomy comes in levels of scope

What autonomy may start is a level of its own, beside how far it settles stops (project `self-healing-autonomy`):

1. First level: autonomy acts only on tasks that are already tasks and already released.
   It settles their stops and lands them, and starts no new work.
2. Next level, a fuller autonomy: the orch also picks up the notes that runs and other agents file on the board, and incoming issues,
   decides what to do with each, and may turn them into tasks and start them.

Turning a note or issue into a task is the risky step, since autonomy could start large work the operator would not approve.
Raddle splits are the example: their first draft is regularly reshaped by the operator, as project `self-healing-autonomy` went from eleven parts to five.

## Operator decision (2026-11-30): a periodic dobby check drives it under `full`

`beam.autonomy: full` is to mean full autonomy, which today it lacks:
incoming bugs are to be triaged and fixed automatically, and board intake run automatically too.
The mechanism is a periodic dobby check: dobby looks for what needs doing and sends a creel message to the orch or orchs it concerns, which then act.
It is lym code in dobby, not an orch procedure; the orch's part is acting on dobby's message.

## Idea

Under `full`, a periodic dobby check:

- checks the hub repository for open issues itself, as `lym board intake list` does, at no model cost;
- when the list is non-empty, spawns an intake agent of its own, bound to the intake rules the orch role gives its intake fork today (note, fold, close as noise or as already fixed), so the orch never runs intake (operator, 2026-11-30);
- when that agent ends, mails the orch one line naming the notes it filed and the issues it closed, since the orch does not watch the board by itself;
- finds new bug notes on the board and mails the orch to triage them, bundle them by package, chain them against running and waiting tasks, and start them as darn light;
- reports what was started.

It shares its home with the stuck-run check of `dobby-stuck-run-sweep` and with the stop settling that project `self-healing-autonomy` builds.

## Open

- What the check never starts on its own; likely raddle splits, projects, features, and darn solid or wide.
- How the scope levels combine with `beam.autonomy`'s levels `true` and `full`; the 2026-11-30 decision ties the second level to `full`.
  Under both, the orch role (`contracts/orchrole/role-autonomy.md`) has the orch file no task beyond a merge task;
  the role must change so that under `full` the orch files and starts bug tasks on dobby's message.
