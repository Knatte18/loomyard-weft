# The gate fails a touched Go test package over its time budget after one re-run, with hub-set exemptions

`budget-package-check` · Task · feature, gate, pattern · draft

Decision record: [Sketch](decision-budget-package-check.md)

Depends on: [`budget-only-verdict-sites`](design-budget-only-verdict-sites.md), [`fabric-tests-flows`](design-fabric-tests-flows.md)

Filed from the Sketch `test-package-time-budget`.

Takes: From budget-only-verdict-sites: `gateslot.FindBudgetFindings` and the budget line's form fixed in its contract (opening `budget findings: `, packages joined by `, `, `; other failures: none|stand`, `; way forward: `); this part builds `gateslot.BudgetLine` rendering that form and tests it round-trips through the finder. `finalize-tier2-no-cache` and `gate-filter-report-fixes` have landed, so this run lands second for both open risks: it sums a package's events over every command of a tier run, and prints the finding through the printer `gate-filter-report-fixes` left. It waits for `fabric-tests-flows`, the last open fabric test task, so no D6 ceiling on `internal/fabricengine` can fail that task before its cut lands.
Delivers: D1: `package_budget_sec` and `package_budget_exempt` in `gateslot` config and template, `Guard`-classified, with load refusals and the ignore warning. D2: the `go-json` counter sums closing `pass` `Elapsed` per package over a tier run's commands, leaves `(cached)` packages unmeasured and keeps top-level test times; carried, reused and `--copies` runs are not checked. D3: the touched set from `parentMergeBase` mapped to package directories, notices for untouched packages, one narrowed cache-off re-run of the touched over-budget packages under the tier run's own slots or its farm lease, which `runFarm` keeps until the re-run ends, killed on shortage, crash, memory pressure or no verdict; its measurements in their own `RunRecord` field, never in `Launches`. D4 gate side: the finding's content, its own line form, the `RunRecord` finding field, the budget-only verdict class and the budget line on every result holding a finding. D5: the droppable notice on an un-narrowed `finalize` call and its listing in `lym gate report`. D6: the change description tells the orch to seed `package_budget_exempt` in the hub layer right after the rebuild. The `PATTERN-test-speed` rule and background, the template comments and the gate package doc.
Exports: `gateslot.BudgetLine`, the two config keys, the `RunRecord` budget fields

The part changes these packages:

- internal/gatecli (about 1150 changed lines)
- internal/gateslot (about 230 changed lines)
- pattern (about 30 changed lines)
