# Send triage batches after a quiet period and after the filing run ends

Under `beam.triage_cadence: batch`, a line went when the oldest fresh note had waited `beam.triage_batch_min`,
or when the count of fresh notes was reached, whether or not a burst of notes had ended.
A lone note waited the whole window.
A batch can now go as soon as a burst ends, and a run's follow-up notes are held while the run is in flight.

## What changes

- A `batch` line goes once every fresh `batch` note is at least `beam.triage_quiet_min` old, a new per-task key, default 5.
  A lone note therefore goes after 5 quiet minutes, where the default wait was 60.
- Under `batch`, a note that an agent of a run files waits until that run lands, halts, pauses or is cancelled.
  Meanwhile no line lists it, a sweep line included, and it does not count toward the quiet period or `beam.triage_batch_count`.
- A note the operator or an orch files follows the quiet period alone.
- `beam.triage_batch_min` is now a cap on a note's total wait, the wait for its run included, and its default rises from 60 to 240.
- `beam.triage_batch_count` still sends a line at once, and `immediate` and `off` behave as before.

## Design decisions

- **`filed_by` on board entries.**
  The write that adds a note stamps the slug from the session's name, when that session is a non-orch agent of a run of the board's own hub.
  No write changes it afterwards, a payload naming it is refused, and the replay does not merge it as a field.
  Notes that already exist carry none, so they never wait for a run.
- **When a run counts as in flight** (`filingRunsInFlight` in `internal/beamcli`).
  The filer's entry must be a task with a run status, and its run records must read none of landed, cancelled, halted or paused.
  Records that read no run count as in flight, since another machine may drive the run;
  the cap bounds that wait.
  Records that fail to read are logged and do not hold the note.
- **The quiet period is measured from a note's creation, not from its release.**
  A released note can go on the next tick if no fresh `batch` note is younger than its own quiet period.
- **Hubs that set a short cap are told, not rewritten.**
  Two config reinterpretations flag a `beam.triage_batch_min` below 240, each with the command that raises it.
  They read `beam.yaml` files, run profiles, and the `run_settings` of open notes and of projects that are not beams;
  other board entries are not judged.
  `configreg.Reinterpretation` gains `FlagEntries` for the board-entry case.
- The autonomy table's two triage-key rows name `beam.triage_quiet_min` too.

## Merge danger

**Door:** one-way
**Blast radius:** triage
