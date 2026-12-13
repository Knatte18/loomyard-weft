# Send a triage batch after a quiet period and after the filing run ends

Under `beam.triage_cadence: batch`, a covered note waited `beam.triage_batch_min` from its own creation before a line listed it.
So a burst of notes spread over forty minutes split across several lines, and a lone note still waited the full hour.
This change makes a batch line wait for the burst to end instead.

## What changes

- **Quiet period.** The new per-task key `beam.triage_quiet_min` (default 5, at least 1) sends a batch line
  once every fresh covered note has waited that long since its creation, so none was filed within the quiet period.
  It is read up the board chain like the other triage keys, checked by the same per-task check,
  and listed in the settlement table's `profile-triage-keys` and `set-triage-keys` rows.
- **A run's notes wait for the run.** The board now stamps `filed_by` on a note that a run agent's session adds,
  holding the slug the session name carries (`boardengine.stampFiledBy`, run in the write critical section).
  Only that write sets it, no write changes it, a payload naming it is refused as an unknown field,
  and a replay carries it with the added note as it carries `created`.
  `beamcli.triageNotes` sets `NoteView.FilingRunInFlight` when that slug names a task whose board status is a run status.
  Under `batch`, such a note stays out of every line and counts toward no quiet period until the run lands or is cancelled,
  so the run's follow-ups reach triage on one line.
- **`beam.triage_batch_min` becomes a cap** on a note's total wait, the wait for its run included.
  It still sends a line when a fresh note has waited it, as before, but the quiet period now usually sends the line first.
  Its default rises from 60 to 240 minutes, so the cap fits a typical run's length.
- `beam.triage_batch_count` still sends a line at once.
  Notes the operator or an orch files carry no `filed_by` and follow the quiet period alone.

## Design decisions

- **Cap, not removal, for `beam.triage_batch_min`.** A stuck or long-halted run would otherwise hold its notes forever,
  and so would a stream of notes that never goes quiet.
  The key still sends a line once a fresh note has waited it, as before, so no hub value needs a reinterpretation or a key move.
- **"In flight" reads the board's run status** (`boardengine.IsRunStatus` on the filer's entry), which any machine can read for any run.
  A run that halts keeps its run status, so its notes wait until the run resumes and ends, or until the cap.
  A filer slug that names no task, such as a beam worktree's agent, holds nothing.
- **Only `batch` notes wait for their run;** `immediate` keeps listing a covered note as soon as it is filed.

## Tests

- `TestTaskCreationGuard` checks that a run agent's new note carries `filed_by`,
  and that an orch thread's note and an edited existing note carry none.
- `TestTriageStep_ListsCoveredNotesByCadenceAndLevel` gains cases for the quiet period, the cap on a burst that never goes quiet,
  and a run's note that waits for its run or for the cap.
- `TestHubIntakeDeps_ReadsTheBoard` covers a follow-up note that a run agent filed while its task holds a run status.
- The per-task lookup tables cover the new key's template value, a value set in a place, and a refused 0.

## Merge danger

**Door:** one-way
**Blast radius:** triage
