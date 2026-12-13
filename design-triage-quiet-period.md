# Send a triage line after a quiet period and after the filing run ends

`triage-quiet-period` · Note · enhancement, orch

Depends on: [`triage-lone-note-at-once`](design-triage-lone-note-at-once.md)

## Seen

Under `beam.triage_cadence: batch` a covered note waits `beam.triage_batch_min` from its own creation before a line lists it.
A driver or run that files ten notes over forty minutes splits them across several lines,
while a lone note still waits the full window.
Cadence `immediate` splits a burst at once, so neither setting waits for a burst to end.

## Idea

- A line goes once no covered note has been filed for a quiet period, a new key such as `beam.triage_quiet_min`, default 5,
  in place of the wait from each note's creation; `beam.triage_batch_count` still sends a line at once.
- A note filed by a run that is still in flight waits until that run lands, stops or is cancelled,
  so a run's follow-up notes reach triage in one line; the run's quiet period does not apply to them.
- Notes filed outside any run, by the operator or the orch, follow the quiet period alone.
- `beam.triage_batch_min` goes, or becomes a cap on how long a note waits in total; the run decides which and writes it in the docs.
