# Automatic intake and bug triage under full autonomy

`intake-under-full-autonomy` · Note · feature, dobby, board, orch

Depends on: [`full-autonomy-dobby-check`](design-full-autonomy-dobby-check.md)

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

## Idea

Under `full`, dobby checks for open issues at no model cost and spawns an intake agent when there are any;
new bug notes are bundled by package, chained against running and waiting tasks, and started as darn light.

The design must settle first:

- How provenance survives from an issue to a note, so triage can tell outsider text from text the hub wrote.
- What outsider text may cause on its own: likely a note at most, never a started task without a trusted step between.
- What the check never starts on its own, such as raddle splits, projects, features, and darn solid or wide.
