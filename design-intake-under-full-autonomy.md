# Automatic intake and bug triage under full autonomy

`intake-under-full-autonomy` · Note · feature, dobby, board, orch

## Operator decisions (2026-12-02)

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

## Seen

`full-autonomy-dobby-check` set out to make dobby take in the hub's GitHub issues and triage new bug notes on its own under `beam.autonomy: full`.
Its Discussion spent three rounds and kept finding new defects on one path:
outsider issue text reaching a note that triage reads as trusted, then a started task or an unattended board write
(review finding `d13-provenance-rebuilt-from-issue-numbers`).
The operator took automatic intake and all automatic bug triage, notes filed by runs included, out of that task on 2026-11-30,
to be designed later in this note.
Until then, intake runs only on the operator's word.

A draft design is in D10 to D16 of that task's decision record,
as it stood before the record commit titled "Drop automatic intake and triage (D10-D16)".

## Open

- Whether the orch's triage under `full` files its bundles as draft tasks the operator releases, or releases them itself;
  the glossary says only the operator makes or promotes a task.
- How provenance survives from an issue to a note, so triage can tell outsider text from text the hub wrote.
  Proposed: automatic intake takes only issues by the operator and by lym's own selfreport, and leaves the rest for the operator.
- What the orch's triage never starts on its own, such as raddle splits, projects, features, and darn solid or wide.
- The exact bundling thresholds and the intake interval's default.
