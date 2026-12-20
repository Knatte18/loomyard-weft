---
verdict: CONVERGED
rationale: "The only finding, F1, is MEDIUM of class decision and not design, so round 1 has no gating finding and no BLOCKING one; all three focus departures are rejected as coverage, and F1 stays open for the parent"
---

The decision rule gates on `design` at MEDIUM or worse and on any BLOCKING finding.
Round 1 carries neither.

F1 keeps its class and severity.
Its own entry shows a real choice between D4 (one case per cited clause of a cited test) and the record's Goal (every rule tested in a row or flow), which is what `decision` means.
It mentions `PATTERN-gate-farm` as the cause one Loosened-Check line gives, and cites no violation of that entry.
F1 is not fixed or settled: the review defers it to the parent `ly:orch`, to accept the three gaps or ask for the checks back.

## Focus departures

None is ratified as complete coverage. The decision rule does not turn a rejected departure into `CONTINUE`, so these are gaps for the parent to weigh.

- Removed tests, subtests and rows per package: rejected.
  The test diffs of `internal/driftengine`, `internal/orchengine`, `internal/orchcli` and `internal/beamcli` were not read row by row, and size does not settle the question.
- Loosened-Check holders: rejected.
  The `orchcli`, `orch-cut`, drift and `beam-cut` lines were not verified against their holders.
- Moved rules, new flows, rigs and leftovers: rejected for the rows, flows and rigs of those four packages, which were not read.
  The behaviour check of the moved rules was done.

The review also reports that `_lym/landing/summary.md` did not exist, so D5's per-package deletion list and D7's figures are unchecked.
