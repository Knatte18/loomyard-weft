---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: docs/research/bench-tier-times-neve-septim.md:51
    summary: "The Neve tier 2 row says not available, and the Answer and What the report lacks say the report holds no tier 2 figure, but `lym gate report` holds whole-tree tier 2 records on Neve under gate key `tiers 2 all` (slug neve-gate-parallelism-bench, 2026-12-18)."
    fix: "In docs/research/bench-tier-times-neve-septim.md, fill the `| 2 | Neve |` row of the Figures table from call `1797577544435432428-1782551` (2026-12-18, the `-p=4 -cpu=4` call of neve-gate-parallelism-bench, Neve's default parallelism). Its run record /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/ (grep the call id) and docs/research/neve-gate-parallelism-bench.md give wall 559.3 s, 44,526 passed + 1 failed = 44,527 tests run, CPU 1,275.9 s. Name the call id, its date, and that it ran with seven other runs at a load average of 37.7 to 66.8, in the row's text or in a note under the table, and add a matching row to the Load table. The `lym gate report --slug neve-gate-parallelism-bench` row sums all three calls (3 tier runs, 1518.9 s), so state that the per-call wall comes from the run record. Keep `| 2 | Septim |` at not available, and reword the reason: a `finalize` row names no tier, so a Septim row with one tier run cannot be told apart by tier. Then change the Answer's sentence `tier 2 has no figure` to say only Septim's tier 2 has none. In `## What the report lacks`, change `This leaves out the tier 2 figures` to say it leaves out Septim's tier 2 figure. In _lym/landing/summary.md, change `so it yields no tier 2 figure` to `no tier 2 figure for Septim`."
  - id: F2
    severity: MEDIUM
    class: scope
    location: docs/research/bench-tier-times-neve-septim.md:47
    summary: "The Neve CPU cells of tier 0 and tier 1 say not available, yet the two calls' own run records, the records `lym gate report` reads, hold each package's user and system seconds: 159.5 s at tier 0 and 1,144.2 s at tier 1."
    fix: "In docs/research/bench-tier-times-neve-septim.md, set the CPU s cell of `| 0 | Neve |` to 159.5 and of `| 1 | Neve |` to 1144.2. These are the sums of user_seconds + system_seconds over `package_costs` in /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261219T090444Z-tier0-1273646.json and 20261219T090827Z-tier1-1295305.json. In `## Method`, add each call's run record to the sources, and in the Figures paragraph, say the Neve CPU comes from the run record and the Septim CPU from `package_costs` (whose figures equal the farm records' sums, 139.6 and 826.9). Reword the `**CPU seconds per run.**` bullet so it says the report keeps only the newest cost while each run record still holds its own. In _lym/landing/summary.md, drop `and no CPU time for Neve`."
  - id: F3
    severity: MEDIUM
    class: design
    location: docs/research/bench-tier-times-neve-septim.md:85
    summary: "The tier 1 comparison and Finding 2's 30 % skip a set-up difference. The 2026-12-08 call ran one `go vet && go test` over an explicit package list of the main module with -count=1. The new call runs `./...` of the main module and then a second `go vet && go test` over the network module's packages (`./farmcaller` … `./testkit/testmain`)."
    fix: "In docs/research/bench-tier-times-neve-septim.md, add a bullet under `The comparison is weak:` stating that the new tier 1 call also vets and tests the network module's packages in a second go command, which the 2026-12-08 call did not. The `command` field of each run record shows this: /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261208T074208Z-tier1-2490917.json against 20261219T090827Z-tier1-1295305.json. In Findings item 2, append that part of the 30 % is that added module and the time it takes was not measured apart."
  - id: F4
    severity: LOW
    class: consistency
    location: docs/research/bench-tier-times-neve-septim.md:50
    summary: "Tier 1's tests run differ between hosts, 45751 on Neve and 45696 on Septim, and discovered differs too (45912 against 45858, per `lym gate report`'s calls). The report does not say why, so the two rows do not visibly stand on the same basis, while tier 0's counts are equal on both hosts."
    fix: "In docs/research/bench-tier-times-neve-septim.md, under the Figures table, add one sentence stating that Septim's tier 1 call discovered 54 tests fewer and ran 55 fewer than Neve's, over the same tree. Add whether the 139 tests the farm left to Neve are inside Septim's count. Unverified: the cause of the gap. The report code (internal/gatecli/report.go, runReport) counts a call's skipped_rerun tests apart from discovered and passed, and tier 0's equal counts beside 30 such tests do not settle it, so say the cause is not established if the run records do not show it."
  - id: F5
    severity: LOW
    class: consistency
    location: docs/research/bench-tier-times-neve-septim.md:83
    summary: "The comparison names the earlier record by call id but the new one only as `this study`, and the report never gives its own four calls' ids, while the Goal asks to name the records it compares."
    fix: "In docs/research/bench-tier-times-neve-septim.md, replace `this study` in the comparison table with call `1797671088970312750-1295305`, 2026-12-19. Under `## Method`, list the four call ids: tier 0 Neve 1797670999586037081-1273646, tier 1 Neve 1797671088970312750-1295305, tier 0 Septim 1797671313115889560-1481411, tier 1 Septim 1797671498105130922-1532627."
---

### [BLOCKING] Tier 2 on Neve is reported as unavailable although the report holds it

**Location:** docs/research/bench-tier-times-neve-septim.md:51

**Issue:** The decision record asks for tier 2 figures read from `lym gate report`.
`lym gate report` lists the row `tiers 2 all` / host `neve` / slug `neve-gate-parallelism-bench` with 3 tier runs, and its calls list holds three whole-tree tier 2 calls from 2026-12-18, each discovering 44,580 tests.
This is the same gate-key filter the report's own Comparison section uses for tier 1.
The `-p=4` call is Neve's default setting, so it answers the Question for tier 2 on Neve.
The report instead says tier 2 has no figure, and gives `finalize` aggregation as the reason.
That reason is correct for `finalize` rows but does not cover this record.
Septim's tier 2 does stay out of reach: Septim's `finalize` rows with one tier run do not name which tier that run was.

### [MEDIUM] Neve CPU seconds are in the run records

**Location:** docs/research/bench-tier-times-neve-septim.md:47

**Issue:** `package_costs` keeps the newest cost per package and tier (internal/gatecli/report.go, `latest[key]` replaced when `record.Start.After(kept.Measured)`), so the farm runs did replace the Neve figures in the report.
That part of `## What the report lacks` is correct.
The run records the report reads still carry each run's `package_costs`, though.
For the Neve calls they sum to 159.5 s (tier 0) and 1,144.2 s (tier 1), and the Goal's CPU column can be filled.
I checked the Septim figures: `lym gate report --slug bench-tier-times-neve-septim` gives 139.6 and 826.9, and the farm records sum the same.

### [MEDIUM] The tier 1 comparison skips a set-up difference

**Location:** docs/research/bench-tier-times-neve-septim.md:85

**Issue:** The run record of call `1796715560950226260-2490917` holds one go command over the main module's packages.
The record of call `1797671088970312750-1295305` adds `; go vet './...' && go test -json './farmcaller' … './testkit/testmain'`.
The new call therefore does work the old one did not, beyond the 8 % test growth.
The weaknesses list and Finding 2's `30 % longer` do not name this.

### [LOW] Tier 1 test counts differ between hosts with no explanation

**Location:** docs/research/bench-tier-times-neve-septim.md:50

**Issue:** The two tier 1 rows sit side by side, and Septim's tests-run figure is 55 below Neve's on the same tree.
The report does not say whether the 139 tests re-run on Neve belong to either side.

### [LOW] The compared records are not all named

**Location:** docs/research/bench-tier-times-neve-septim.md:83

**Issue:** `this study` points at no record a reader can look up in `lym gate report`.
Without the four call ids, the new side of the comparison cannot be found.

## Rejected

- The wall, wait and test figures of the four calls match `lym gate report --slug bench-tier-times-neve-septim` and the run records: 84.9, 96.8, 217.9 and 160.9 s, the 84.6 s wait, and 30 and 139 re-run tests.
- 30 % (217.9/167.2) and 8 % (45912/42456) are arithmetically right.
  Only one `tiers <n> all` call predates 2026-12-16, and the earlier whole-tree records are all `finalize` rows, which the report addresses.
- Finding 3's figures match the tier 1 Neve run record's `budget_notices` (78.779 s, 77.037 s, budget 60) and `cost_notices` (cmd/lym 67.35 against 17.15).
- Septim's load average: within the code, only `cmd/testtiming` reads a load average, from local `/proc/loadavg`, and no verb reads it from a farm host.
- Preamble, status `open`, the index outcome wording, and naming `lym` as the repository's own subject follow the conventions.
  The Merge danger call, `two-way`/`docs`, fits a docs-only diff.
