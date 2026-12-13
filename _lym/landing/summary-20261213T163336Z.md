# Make a lone triaged note a task on the line that lists it

Triage grouped the notes a `[dobby triage]` line lists by the package their work touches,
but made a task only of a group of two or more notes, or of a group holding a note marked due.
A lone note waited `beam.triage_wait_h` after its line for its due mark before it became a task,
on top of the `beam.triage_batch_min` it had already waited to be listed:
60 minutes and 24 hours with the shipped defaults.
The batch window already gives notes filed close together their chance to share a line,
so the second wait bought little bundling and delayed small fixes.

Each package group on a line now becomes one task on that line:
a group of one note with profile `light`, a bundle of two or more with profile `solid`.

## Changes

- `contracts/orchrole/role-triage.md`: the grouping rule makes every group a task, and a group of one is promoted as it stands.
- `contracts/stencils/beam/beam-template-triage-agent.md`: the triage agent's grouping step says the same.
- `internal/dobbyengine/triageagent.go`: the darn create write's wording names both forms, `lym board upsert` for a group of one and `lym board merge` for a bundle.
- `internal/dobbyengine/config.go`, `template.yaml`, `doc.go`, `docs/overview.md`, `README.md`: `beam.triage_wait_h` is described as the age at which a covered note still a note comes back, never as a hold on a listed note.

## Design decisions

- The dobby's due mechanics stay as they are: a covered note still a note past `beam.triage_wait_h` is listed due on a later triage line once, and a sweep line takes it.
  Below `full`, where no sweep line runs, that due line is what brings back a note no line made a task, such as one whose `triage_skip` was cleared.
  The due mark no longer decides whether a group becomes a task.
- No code path changes: the board's triage guard already lets a triage strand create a task from one note with profile `light`.

## Merge danger

**Door:** two-way
**Blast radius:** triage
