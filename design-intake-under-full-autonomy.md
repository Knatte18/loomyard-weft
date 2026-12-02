# Automatic intake and bug triage under full autonomy, and one rolling event record per hub

`intake-under-full-autonomy` · Task · sketch, dobby, board, orch, report · starting · Worktree-Create

Decision record: [Sketch](decision-intake-under-full-autonomy.md)

Two parts, designed together because the second records what the first does:
automatic intake and bug triage under `beam.autonomy: full`, and one rolling event record per hub.

## Operator decisions (2026-12-02)

### Intake and triage

- A `lym` verb starts intake: it opens an intake agent in its own window beside the orch, as board-tidy does.
  The agent takes the hub's open GitHub issues onto the board as notes.
- Under `beam.autonomy: full`, dobby starts intake on its own every N minutes, N set in config and shown on the board;
  60 minutes is the proposed default.
  Dobby checks for open issues first, at no model cost, and starts the agent only when there are any.
- Bug triage follows right after an intake that filed new bug notes.
- The orch triages, never a cold agent: it has the whole board and the runs in view.
  Dobby tells the orch after such an intake, and the orch bundles the bug notes by package, chained against running and waiting tasks.
- Triage avoids many small tasks: a bug note waits on the board until it can be bundled,
  such as two or more notes on the same package, or until it has waited long, such as a day.

### Event record

- The operator can be away for a night, about 8 hours.
  When back, they must see what was done, what was chosen and what was processed, without reading a long git log.
- The record holds every event, whether the operator is present or not, not only unattended ones.
- It is one file per hub, updated as events happen, in chronological order.
- Old lines drop out as they age past a retention bound.
- Intake and the orch's triage write their choices to it.

## Seen

### Intake and triage

`full-autonomy-dobby-check` set out to make dobby take in the hub's GitHub issues and triage new bug notes on its own under `beam.autonomy: full`.
Its Discussion spent three rounds and kept finding new defects on one path:
outsider issue text reaching a note that triage reads as trusted, then a started task or an unattended board write
(review finding `d13-provenance-rebuilt-from-issue-numbers`).
The operator took automatic intake and all automatic bug triage, notes filed by runs included, out of that task on 2026-11-30.
Until this lands, intake runs only on the operator's word.

A draft design is in D10 to D16 of that task's decision record,
as it stood before the record commit titled "Drop automatic intake and triage (D10-D16)".

### Event record

What happens on a hub is spread over many places today:

- landings in git history and dobby's creel notices;
- the orch's settlements, such as `lym loom circling continue` or `accept`, `lym loom decision add --by parent` and `lym loom resume`, in each run's records;
- releases, promotions, chaining and removals the orch writes to the board, in Bolt's history;
- account steering and config changes the orch makes, in config history;
- halts and their settlements, in dobby's log and the runs' records;
- severe halts, on Slack.

No one place lists them in order with the reason for each choice.

## Idea for the event record

One append-only file of every event, each line with time, actor, the entry by handle and slug, what was done and why.

- Dobby writes what it does itself: starts, landings, halts it saw, settlements it made, intake runs.
- The orch writes its choices: releases, chaining, settled escalations with the option taken, account and config changes.
  Every `lym` verb that settles a stop, writes the board or changes config writes its line itself, so none is forgotten.
- Lines older than a retention bound set in config are pruned, such as by `lym cleanup`'s logs segment.
- `lym report digest --since <time>` renders a span of it as a short readable summary grouped by entry:
  what landed, what is running or halted and on what, what was chosen and why, and what waits for the operator.

## Open

- Whether the orch's triage under `full` files its bundles as draft tasks the operator releases, or releases them itself;
  the glossary says only the operator makes or promotes a task.
- How provenance survives from an issue to a note, so triage can tell outsider text from text the hub wrote.
  Proposed: automatic intake takes only issues by the operator and by lym's own selfreport, and leaves the rest for the operator.
- What the orch's triage never starts on its own, such as raddle splits, projects, features, and darn solid or wide.
- The exact bundling thresholds and the intake interval's default.
- The event record's place: the prime's `.lym/`, or Bolt, so every machine of the hub sees one record.
- The retention bound's default.
