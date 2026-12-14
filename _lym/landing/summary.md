# Hold an agent's notes from triage until it ends, at every cadence

Under `beam.triage_cadence: immediate` each covered note went to triage the moment it was filed.
An intake pass over the hub's GitHub issues files one note per issue, so each went out on a line of its own,
and under `batch` its notes could split across lines as the pass ran.
Only a `batch` note a run's agent filed waited for that run.

Now every note an agent files in a burst waits for that agent, under every cadence but `off`,
and the agent's notes then go to triage together on one line at once.
A note the operator files keeps its cadence: under `immediate` it still goes at once.

## What changes

- `NoteView.FilingRunInFlight` becomes `FilerInFlight`, joined by `FiledByRun` and `Issues`.
  The hub wiring in `internal/beamcli/dobbytriage.go` fills `FiledByRun` from the note's `filed_by` stamp and `Issues` from the note's issue numbers.
- `waitsForItsRun` becomes `waitsForItsFiler` and holds a note under `immediate` as well as `batch`.
  `beam.triage_batch_min` still bounds the wait, so a filer that never ends cannot hold its notes forever.
- `markIntakeFiled` (`internal/dobbyengine/intake.go`) marks the intake agent's notes as waiting while its record stands:
  a note created at or after the agent's start that names an issue of its listing.
  The triage step reads the intake record each tick to do this.
- `triageLineGoes` sends a line as soon as a fresh note carries `FiledByRun`.
  Such a note becomes fresh only once its run has ended or its wait has run out, so the run's notes go at once,
  whatever the quiet period.
  The intake agent's notes go at once through the line its conclusion already owes the triage.
- The package docs, `docs/overview.md`, the `beam.triage_*` comments in `internal/dobbyengine/template.yaml`
  and the `beam.triage_cadence` value docs in `internal/beamsetting` now describe the wait as above.

## Design decisions

- The intake agent's notes are recognised by issue number and creation time against its standing record,
  not by stamping `filed_by` for the intake strand.
  That leaves the note record format as it is:
  `filed_by` names a run's slug, and the intake strand's writes are already limited to notes that name issues of its listing.
- `beam.triage_batch_min` now also bounds the wait of a run's or intake agent's note under `immediate`.
  The key's values keep their meaning, a count of minutes, so no config reinterpretation ships.
  Its default of 240 minutes is far above the intake agent's 30-minute limit, so an intake pass's notes stay on one line.
- A run's notes go at once when the run ends because they carry `FiledByRun`, with no new state in the dobby's record.

## Tests

- `TestTriageStep_ListsCoveredNotesByCadenceAndLevel` in `internal/dobbyengine/intake_test.go`:
  - `ANoteOfARunInFlightWaitsForTheRunThenGoesAtOnceOrAtItsCap` now has a `batch` note go within its quiet period once its run ends,
    and an `immediate` note wait for its run until `beam.triage_batch_min` passes.
  - `AnIntakeAgentsNotesWaitForItsConclusionThenGoAsOneLine` is new.
    While an intake agent runs, an `immediate` note and a `batch` note it filed are held back while the operator's note goes.
    On its conclusion both go on one line.
- `TestHubIntakeDeps_ReadsTheBoard` in `internal/beamcli` pins `Issues`, `FiledByRun` and `FilerInFlight` as the wiring reads them.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
