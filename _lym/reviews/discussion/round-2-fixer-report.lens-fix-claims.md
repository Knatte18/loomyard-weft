```yaml
lens: fix-claims
outcome: reported
```

Fix-claims lens: checking that each claim the fix added or rewrote holds against the code at HEAD.

**MEDIUM**: D3's added sentence "and that row's `latest.measured` equals the call's start time, named beside the figure", and the same wording in the fifth acceptance criterion ("with the row's `latest.measured` equal to that call's start time").
- **Problem:** `latest.measured` is not the start of the `lym gate test` call. It is the start of the tier run's record, which can come after the call starts, for example after a slot wait. So the equality the fix requires may not hold even for the right figure.
- **Evidence:**
  - `internal/gatecli/report.go:331` sets `Measured: record.Start`.
  - `internal/gatecli/tierrun.go:451` builds the record with `Start: end.started`, which is the tier run's own start.
  - The report shows that same value as `tier_runs[].start` (`internal/gatecli/report.go:429`, `Start string json:"start"`). The evidence that matches is that row's `start`, with its `call_id`, not the call's start time.
- **Note:** D9 had already used "start time" before this round. Only the new equality claim in D3 and the criterion is new.

**Claims that hold:**
- A carried tier writes no `PackageCosts` (`internal/gatecli/run.go:745`), and `latest` is the newest costed record (`internal/gatecli/report.go:328-331`).
- `--no-carry` is not in `changesCost`, and `newRatchetPolicy` does not check it (`internal/gatecli/ratchet.go:81-82`), so the call records its costs.
- The report's JSON path is `package_costs[].latest.measured` (`internal/gatecli/report.go:504`, `:515`).
- D6's claim about fix-plan and fix-verify holds. Their tests reach the fixer only through a hand-written reply and `fx.Reed.Strands = nil` (`fixplan_test.go:35`, `:46`; `fixverify_test.go:70`, `:81`).
- The CLI stand-in mapping D3 added matches `webster-shed.md`.
- D4's rule covers `auditseverity_test.go`.

No throwaway repositories created.

Tool calls:
1. `report.go` `packageCostRow`, `ratchet.go` filter and the gate's start-time output. My context lacked the report row's JSON field names.
2. `report.go` and `gateslot` JSON tags, the `Start` assignments in `run.go`, and `fixplan_test.go`. My context lacked where a record's start shows and what fix-plan's test uses as stand-ins.
3. `report.go:418-432` and the `Start:` assignment in `tierrun.go`. My context lacked how a non-carried record's `Start` is set.
