# Timing report splits review out of the implementer phase

`timing-report-implementer-split` · Task · enhancement, report · running · Code-Burler-Review

## Seen (2026-12-03)

`implementer-time-breakdown` (`docs/research/implementer-time-breakdown.md`) found that `lym report timing` misreads the implementer phase:

- Its `webster` phase also counts code review and the change description.
  Over seven jacquard runs the reported median was 150.7 min, while the median implementer row was 82.9 min.
- A batch recorded `waiting`, such as `kde-window-placement-build`'s 506 min of waiting on operator probes, counts as active implementer time.

## Idea

`lym report timing` reports code review and the change description apart from the implementer row,
and counts a batch recorded `waiting` as a wait.
