# Hold a driver run's or intake agent's notes from triage until it ends

Under `beam.triage_cadence: immediate` each covered note went to triage the moment it was filed.
An intake pass over the hub's GitHub issues files one note per issue,
so under `immediate` or `batch` its notes could split across several lines as the pass ran.

Now a note filed by the intake agent or by a driver run's agent (run profile `driver`) waits for that agent,
under every cadence but `off`, and the agent's notes then go to triage together on one line at once.
A note the operator, an orch or any other run's agent files follows its cadence alone:
under `immediate` it goes at once, and under `batch` it no longer waits for the run that filed it.
The exception: while the intake agent runs, any note created since it started that names an issue of its listing is held,
whoever filed it.

## What changes

- `internal/beamcli/dobbytriage.go` reads which `filed_by` stamps name a driver run,
  from the task's profile or else its recipe's default profile.
  A run or profile that does not read is logged, and its notes do not wait.
- `NoteView.FilingRunInFlight` becomes `FilerInFlight`, joined by `FiledByRun` and `Issues`.
  `waitsForItsRun` becomes `waitsForItsFiler` and holds a note under `immediate` as well as `batch`.
- The prime dobby's triage step reads the intake record each tick
  and holds notes created since the intake agent started that name an issue of its listing.
  A failed read is logged and triage goes on.
- A fresh note with `FiledByRun` sends a line at once, so a driver run's notes skip the quiet period once it ends.
- A config reinterpretation flags each place that sets `beam.triage_cadence: immediate`:
  the `beam.yaml` files, the `run_settings` of open notes and plain projects, and run profile blocks.
  Each line gives the command that caps the wait.
- The package docs, `README.md`, `docs/overview.md`, the triage role file and the `beam.triage_*` comments follow.

## Design decisions

- Only driver runs and the intake agent file notes in bursts that are held.
  An ordinary run's note is not held, so that under `immediate` it is triaged at once.
- The intake agent's notes are recognised by issue number and creation time against its standing record,
  not by a `filed_by` stamp, so the note record format is unchanged.
- `beam.triage_batch_min` now also bounds the wait under `immediate`, so a filer that never ends cannot hold notes forever.
  Its default of 240 minutes is well above the intake agent's 30-minute limit.

## A reported delay this does not change

An intake-filed bug note of 2026-12-14T08:57:53Z reached no triage line in the following 40 minutes under `batch`.
The likely cause is that it carried `outsider_text`, which keeps a note out of every triage line by design.
The note is no longer on the board, so this is unconfirmed.

## To check by hand

- **Whether every run's note waits under `immediate`**, in `filingRunsInFlight` (`internal/beamcli/dobbytriage.go`).
  It should not: confirm that of the runs only one of profile `driver` sets `FiledByRun` or holds its notes,
  and that the docs and flag text say the same.
- **The `batch` wait for ordinary runs is gone.**
  On `main`, a `batch` note from any run's agent waited for that run.
  Now one ordinary run's follow-up notes can reach the orch on several lines while the run is still going.
  Confirm that this is wanted under `batch`, the default cadence.
  No reinterpretation flags this difference.

## Merge danger

**Door:** one-way
**Blast radius:** dobby
