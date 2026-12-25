# Give a note from a run's agent the project of the run's entry

A note that a run's agent added without naming a project landed in the root.
There the prime's dobby triaged it, and a bug in what a beam builds never reached the beam's own tasks.

The board now places such a note in the project of the run's entry:
the project a task names, or the beam itself on the beam's own run.
This holds for `lym board upsert`, `upsert-batch` and `merge`.
The answer's `notice` names the chosen project and the upsert that chooses another one or none.

These writes behave as before:

- A payload that names a project keeps it, and `"project":""` leaves the note in the root.
- The note stays in the root when the run's entry has no project, or when that project is done or gone.
- Notes from the operator, an orch or a run of another hub, and edits of an existing note, are not touched.

The rule for agents stands once, in `loom-fragment-run-limits`, and the sampler's prompt points to it.

## Design decisions

- The rule applies to the entries the write leaves, together with which payloads carry a `project` key.
  An absent key and an empty value would otherwise look the same.
- A project that a run holds takes no new member, so the note stays in the root there too.
  Placing it would have made the board refuse the write.
- A merge still gives the kept entry the project of the first entry it removes, also when the payload's `project` is empty.
  The run's project applies only when that gives none.
- `lym board intake import` is unchanged, since its payload cannot name a project and so could not opt out.
- Notes that lym files itself for an arbiter are unchanged, since those writes carry no agent's session name.
- The help text of `lym board upsert` is at its length cap, so the rule stands in the package docs and the notice instead.

The tests are rows in `TestTaskCreationGuard` and checks in the existing CLI step on a task session's notes.
There is no new top-level test.
`TestTaskCreationGuard` now seeds each row's board in one batch write instead of one write per entry,
so the project entries the new rows need do not make every row slower.

## Merge danger

**Door:** two-way
**Blast radius:** board
