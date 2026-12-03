# Research: where a run's implementer phase goes

Adds `docs/research/implementer-time-breakdown.md` and its line in `docs/research/README.md`.
The report asks why a Weaver or Webster phase takes over two hours,
and what stalled `kde-window-placement-build` for 14h47m awake over three batches.
It reads the records, transcripts and journal of ten landed runs.
No code changed.

## What the report finds

- The phase `lym report timing` reports as `webster` also counts code review and the change description.
  Over seven jacquard runs the reported median is 150.7 min,
  the median implementer row 82.9 min, and the median time per batch 11.6 min.
- In the implementer rows of the nine runs other than the stalled one (851.8 min),
  agent turns are 42.1%, gate runs 39.5%, gate-slot waits 11.8%, gate fixers 5.5% and the rest 1.1%.
- `kde-window-placement-build` spent 506.2 of its 698.7 implementer-row minutes in its first batch
  waiting for desktop probes that only the operator could run.
  The timing report counts that wait as active implementer time.
- The report names where time can be cut: operator-only steps inside the implementer row, gate-slot waits and gate runs.
  Each figure bounds a saving from what the runs spent; no change was tried.

## Design decisions

- The sample is the ten latest landed runs that ran Weaver or Webster, with the stalled run among them.
  That run is twelfth latest, so it takes the tenth place and the two runs between are skipped as over the cap.
- Gate fixers are counted from session transcripts,
  because `lym report fixers` lists no implementer row of the sample.
- The scripts that computed the split are not committed.
  The tier run records they read are deleted after 14 days, so the report states its method instead.
- Besides the implementer row, the report splits the review time that the timing report counts in the same phase,
  since the 14h47m includes it.

## Merge danger

**Door:** two-way
**Blast radius:** docs
