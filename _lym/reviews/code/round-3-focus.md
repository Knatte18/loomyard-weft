---
round: 3
focus:
  - "In `_lym/landing/summary.md`'s Measurements section, check that the After rows and the Count table come from runs at the final commit, two runs per tier, and that the counts of `hubreconcile.Ensure*(` calls in `internal/hubreconcile`'s `_integration_test.go` files match HEAD."
  - "Check that every claim of walks 'halved' or cut matches those counts: the summary's title line, the `internal/hubreconcile` outcome line in `docs/research/README.md`, and the outcome in the preamble of `docs/research/speed/test-time-remeasure-2026-12-06/report.md`."
  - "Check whether the tier1 package time of `./internal/hubreconcile` meets the board entry's 5 s bar at HEAD, and where it does not, whether the summary states the measured figure plainly rather than claiming the bar met."
  - "If the diff changes test structure to cut tier1 time, check that each behaviour a removed or merged walk asserted is still held by a test, per the Loosened-Check rule."
---

Round 2 left one open finding, on the tier1 time target and the stale figures.
