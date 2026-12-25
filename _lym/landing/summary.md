# File a run agent's note with no project in the run's project

A note that a run's agent adds without a `project` key now goes into the project of the run's entry instead of the root.
A note in the root is triaged at the prime's autonomy level and by the prime's dobby,
so a bug found in what a beam builds never reached the beam's own tasks.

## What changes

- `lym board upsert`, `upsert-batch` and `merge` place such a note in the project the run's entry names,
  or in the entry itself when it is a project, as on a beam's own run.
- The answer's `notice` names the chosen project and the command that moves the note elsewhere.
- A write that names a project keeps it, and `"project":""` leaves the note in the root.
- In a `merge`, a note that would otherwise have no project, `"project":""` included,
  still takes the project of the first entry removed when that entry names one.
- The note stays in the root when the run's entry has no project,
  or when that project is done, off the board or held by a run, since it then takes no new member.
- Only a new note from a run of the board's own hub is placed.
  Edits to existing notes, notes filed by the operator or an orch, and notes from another hub's run are unchanged.

The rule is stated in the run-limits prompt fragment and in `docs/overview.md`, and the sampler prompt now points to it.
The goal-driven research study records its gap 9 as acted on.

## Design decisions

- The default applies when the `project` key is absent, not when it is empty,
  so a finding about something else can still be put in the root on purpose.
- The placement happens inside the same locked write as the upsert (`placeRunNotes` in `internal/boardengine/noteproject.go`).
- `hubRunSlug` now decides for both `filed_by` and the default project whether a session is a run of this hub.

## Merge danger

**Door:** two-way
**Blast radius:** board
