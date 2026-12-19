```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix agrees with its surroundings and covers each finding's full set.

Finding sets left unchecked: none. I checked F1–F4 from context only.

1. **MEDIUM**: `_lym/landing/summary.md`, "The cost ratchet judges these cases the same way, though it also records nothing outside a hub or for copies and checkout calls."
   - The sentence is false for two of the cases it covers, a watched-test skip and a tool-skipped package.
   - `checkCosts` in `internal/gatecli/ratchet.go` still judges both and writes their `package_costs` into the record. It does not look at `run.skip` or `toolSkips`.
   - Only `addMeasurement` leaves them out, from the measurements a finalize call keeps for baselines.
   - The claim holds for those kept measurements, not for what the ratchet judges or records.

2. **LOW**: `_lym/landing/summary.md`, the new `cpu_seconds` list, "A record with no package cost has no `cpu_seconds`, which covers each of these".
   - One case is missing: a run whose costed packages all failed.
   - `checkCosts` takes a cost only when `measured.measured && !measured.failed && measured.costed`, so such a run has no `package_costs`, although its packages did print cost lines.
   - The last bullet, "a run in which no package printed a cost line", does not cover it.

The other changed text agrees with its siblings: the `runlog.go`, `countersdoc.go` and `budget.go` comments, the report's long help against `doc.go`, and the `runReport` comment.

Tool calls: none.
