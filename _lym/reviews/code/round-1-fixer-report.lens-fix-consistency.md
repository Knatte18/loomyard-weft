```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set against its surroundings.

- **MEDIUM**: `internal/gatecli/doc.go`, `# Report` section, the added sentence "A partly carried tier ... counts in `partly_carried` alone."
  The code does not hold this. In `internal/gatecli/report.go` `runReport`, a record with `ReusedFrom` and no `Carried` skips only `group.runs`, then still adds to `waitSeconds`, `wallSeconds` and the launch totals. The new `report_test.go` row confirms it (`WallSeconds` went from 10 to 11). The sentence just below uses "counts only in ... and adds nothing to the other totals" for abandoned records, so "alone" reads the same way. The `Long` help text says it correctly: "counts in partly_carried and not in tier_runs".

- **LOW**: `_lym/landing/summary.md`, `## Tests`.
  The section still lists only the earlier tests. It leaves out what this fix added: the `report_test.go` row for `partly_carried`, the inert-carry assertions and narrowed-then-`--all` subtest in `scopes_integration_test.go`, and the package-entry and `Runs` assertions in `green_test.go`. The "What changes" and "Design decisions" sections above it were updated.

- **LOW**: `internal/gatecli/green.go`, doc comment of `recordGreen`.
  It still says "a same-key package entry joins the key's packages". `greenRecord.with` now also joins the two entries' `Runs`.

Tool calls:
1. `git grep` for `tier_runs`, `partly_carried`, `reused_from`, `ReusedFrom`, `.Carried`, `green.json` and run-naming phrases: my context did not show whether other docs, specs or readers outside the changed files depend on these. It turned up no further twin that needs a change.
