# Drop the immediate triage cadence

`triage-drop-immediate` · Note · enhancement, dobby, config

## Seen

`beam.triage_cadence: immediate` sends each covered note to triage the moment it is filed,
so a driver or run that files several notes in a row splits them across lines that each triage alone.
Cadence `batch` with `beam.triage_quiet_min` already sends a burst as one line once it ends,
and a lone note after the quiet period, so `immediate` gives nothing `batch` lacks.

## Idea

Drop `immediate` from `beam.triage_cadence`, leaving `batch` and `off`.
A config that sets `immediate` is carried to `batch` by the reconcile, with a notice saying so (operator, 2026-12-14).
