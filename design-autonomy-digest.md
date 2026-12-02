# An autonomy digest lists every unattended action and choice, readable after a night away

`autonomy-digest` · Note · feature, dobby, orch, report

## Operator wish (2026-12-02)

Under full autonomy the operator can be away for a night, about 8 hours.
When back, they must see what was done, what was chosen and what was processed,
without reading a long git log.

## Seen

What happens under autonomy is spread over many places today:

- landings in git history and dobby's creel notices;
- the orch's settlements, such as `lym loom circling continue` or `accept`, `lym loom decision add --by parent` and `lym loom resume`, in each run's records;
- releases, promotions, chaining and removals the orch writes to the board, in Bolt's history;
- account steering and config changes the orch makes, in config history;
- halts and their settlements, in dobby's log and the runs' records;
- severe halts, on Slack.

No one place lists them in order with the reason for each choice.

## Idea

An autonomy digest per hub: one append-only record of every unattended action, each with time, actor, the entry by handle and slug, what was done and why.

- Dobby writes what it does itself: starts, landings, halts it saw, settlements it made, intake runs.
- The orch writes its choices through a `lym` verb: releases, chaining, settled escalations with the option taken, account and config changes.
  Every orch verb that settles a stop or writes the board under autonomy writes its line itself, so none is forgotten.
- `lym report digest --since <time>` renders it as a short readable summary grouped by entry:
  what landed, what is running or halted and on what, what the orch chose and why, and what waits for the operator.
- Intake and bug triage under full autonomy (`intake-under-full-autonomy`) write their choices here too.
