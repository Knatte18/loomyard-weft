# One rolling event record per hub lists every action and choice in order, readable after a night away

`autonomy-digest` · Note · feature, dobby, orch, report

## Operator decisions (2026-12-02)

- The operator can be away for a night, about 8 hours.
  When back, they must see what was done, what was chosen and what was processed, without reading a long git log.
- The record holds every event, whether the operator is present or not, not only unattended ones.
- It is one file per hub, updated as events happen, in chronological order.
- Old lines drop out as they age past a retention bound.

## Seen

What happens on a hub is spread over many places today:

- landings in git history and dobby's creel notices;
- the orch's settlements, such as `lym loom circling continue` or `accept`, `lym loom decision add --by parent` and `lym loom resume`, in each run's records;
- releases, promotions, chaining and removals the orch writes to the board, in Bolt's history;
- account steering and config changes the orch makes, in config history;
- halts and their settlements, in dobby's log and the runs' records;
- severe halts, on Slack.

No one place lists them in order with the reason for each choice.

## Idea

An event record per hub: one append-only file of every event, each line with time, actor, the entry by handle and slug, what was done and why.

- Dobby writes what it does itself: starts, landings, halts it saw, settlements it made, intake runs.
- The orch writes its choices: releases, chaining, settled escalations with the option taken, account and config changes.
  Every `lym` verb that settles a stop, writes the board or changes config writes its line itself, so none is forgotten.
- Lines older than a retention bound set in config are pruned, such as by `lym cleanup`'s logs segment.
- `lym report digest --since <time>` renders a span of it as a short readable summary grouped by entry:
  what landed, what is running or halted and on what, what was chosen and why, and what waits for the operator.
- Intake and bug triage under full autonomy (`intake-under-full-autonomy`) write their choices here too.

## Open

- The file's place: the prime's `.lym/`, or Bolt, so every machine of the hub sees one record.
- The retention bound's default.
