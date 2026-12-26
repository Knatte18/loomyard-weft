# Add the groundwork profile, whose run turns its entry into a dossier note

`groundwork-dossier` · Task · feature, board, profiles, darn, dobby · running · Code-Burler-Review

Decided by the operator on 2026-12-26.
The project's body holds the whole design this is a part of.

## What it does

- A new profile for `darn` tasks, `groundwork`, for a study that answers whether something can and should be built.
- Its run lands no code and commits no report to the code repository.
- When the run is done, its entry becomes a note of a new built-in type, `dossier`, with handle D, whose body holds the whole report.
  A `motif` run does the same today: its entry becomes a Sketch that holds the decision record.
- The operator or the orch hears that it is done, as for a Sketch.

## The line to `research`

- `research`: the report keeps its value after the decision, so it goes to the code repository, as today.
- `groundwork`: the report answers whether something can and should be built, so it becomes a dossier.
- In doubt, `research`.

This line goes into `lym board entry-types` and the profile descriptions, stated once.
The two profiles share the instructions on how to study; only where the report goes differs.

## A dossier's life

- Triage and the autonomy module make no task of it and remove none: the operator judges it.
- On a yes, a project or a task is made; its body gets the conclusion and a pointer to the dossier, never the whole report.
  The dossier stays until that work is done.
- On a no, it is deleted.

## The report

It states the feasibility and what it rests on, what the work needs, the largest risks,
and whether the idea suits a goal project, one that works by itself towards checks that can be run.
