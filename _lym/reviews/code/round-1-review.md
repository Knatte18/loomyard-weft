---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: docs/research/speed/gate-test-parallel-2026-11-30.md:102
    summary: The run withheld -parallel=12 from tier2 although no call showed a failure the flag causes, and the decision record gives no other ground for withholding it.
    fix: "Apply the flag to tier2 as the decision record asks, keeping its existing flags: run `lym config gate --set 'tiers.tier2.env.GOFLAGS=-trimpath -p={parallel} -parallel=12'` and confirm with `lym config gate --print`. Then rewrite the report to match: the tier2 bullet of `## Answer in brief` (line 12, \"so only tier1 takes the flag\"), the tier2 bullet of `## Reading` where it argues against the flag, and `## Change` (lines 97-104), which should name both tiers' new GOFLAGS. In `_lym/landing/summary.md`, change the title and first paragraph to name tier1 and tier2, and drop the \"tier2 keeps its flags\" design decision. Reword the commit message's \"so only tier1 takes the flag\" when the branch is next amended or a new commit is made. The wall finding stays in the report as a measured result."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: docs/research/speed/gate-test-parallel-2026-11-30.md:73
    summary: "The load table says run 7 had no run beside it, but a tier1 run (slug finalize-tier0-merged-scope, slot held 19:06:44 to 19:08:40) ran beside it for all 89 s, so \"the two runs that had the hub to themselves, 1 and 7\" is false."
    fix: "Change row 7 of the `## Load beside each run` table (line 73) to `| 7 | tier1 89 s |`. Rewrite lines 75-76 so only run 1 is named as having the hub to itself: tier1 with the flag at 64 s. Drop the tier2 figure from that sentence, or say that run 7, tier2 without the flag at 89 s, ran beside a tier1 run for all of its time."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: docs/research/speed/gate-test-parallel-2026-11-30.md:10
    summary: "The tier1 improvement claim compares this branch's runs with the study's runs without the flag, but the before figures are not from the current code, and the claim does not name the set-up differences: another tree (2 646 tests there against 2 657 here), the study's `-debug-actiongraph` argument, and different runs beside each."
    fix: "Where the tier1 gain is claimed, at line 10 and line 81 of the report, in the first tier1 bullet of `## Measurements` in `_lym/landing/summary.md`, and in the commit message when it is next amended, state that the runs without the flag are the study's own. Name the differences: those runs were made at an earlier tree, with 2 081 tests passed and 565 skipped against 2 088 and 569 here; they passed `-debug-actiongraph=<file>`; and they had other runs beside them (call 1 beside a tier1 run for 120 s, call 3 beside a tier1 run for 56 s and a tier0 run for 52 s). Also say that this branch made no tier1 run without the flag, so the gain is not measured on one tree. Taken from `docs/research/gate-cpu-study.md`, section `## Measured gate runs`."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: docs/research/speed/gate-test-parallel-2026-11-30.md:77
    summary: "\"Runs 2 and 3 ... with another run beside them for most of their time\" is false for run 2: other runs overlapped it for about 38 of its 82 s."
    fix: "Reword line 77 so it holds for both runs, e.g. \"Runs 2 and 3 took about 18 s more than run 1, with another run beside them for about half (run 2) and all (run 3) of their time.\""
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: docs/research/speed/gate-test-parallel-2026-11-30.md:35
    summary: "The report counts 13 packages \"whose tests call tiergate.Require(t, 2)\" and says the gate left out three, but `cmd/lym`, `internal/impactset` and `internal/testcover` hold the call only inside string fixtures and have no tier2 tests."
    fix: "At line 29 replace `<the 13 packages whose tests call tiergate.Require(t, 2)>` with `<the 10 packages with tier2 tests>`. Rewrite line 35 to say that tier2 has 10 packages with tests, and that `cmd/lym`, `internal/impactset` and `internal/testcover` quote `tiergate.Require(t, 2)` only in string fixtures, at `cmd/lym/tierpurity_test.go:177`, `internal/impactset/tiertests_test.go:20` and `internal/testcover/spawnscan_test.go:114`."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/speed/gate-test-parallel-2026-11-30.md:17
    summary: "\"No run beside a measured run failed from it\" names no evidence, and leaves out that one run beside run 4 failed: the tier0 run 20261130T180230Z-tier0-120042, whose TestCLIForm_EveryCommand in cmd/lym failed in 0.00 s."
    fix: "Under the `**Runs beside it:**` bullet (line 17), or below the `## Load beside each run` table, name the one failure beside a measured run. It was a tier0 run beside run 4 whose `cmd/lym` test `TestCLIForm_EveryCommand` failed in 0.00 s. Give the reason it is not the flag's doing: the flag reached only the measured run's own `go test`, and a check that fails in 0.00 s is not a load timeout."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/README.md:198
    summary: The new report is missing from the research index's speed section, where the recent studies it follows on from each added their own line.
    fix: "Add a line after line 198 of `docs/research/README.md`, in the `## speed — test and start time` list: `- [gate-test-parallel-2026-11-30](speed/gate-test-parallel-2026-11-30.md) — tier1 and tier2 gate runs with and without -parallel=12: walls, failures and the load beside each run.` Adjust the tier wording to match F1's outcome."
---

## Findings

### [BLOCKING] tier2 withheld from the flag against the decision

**Location:** `docs/research/speed/gate-test-parallel-2026-11-30.md:102`, with `_lym/landing/summary.md` and the live gate config.

**Issue:** The parent's decision allows only one outcome per tier.
If no call shows a failure that the flag causes, the run applies `-parallel=12` to both `tiers.tier1.env.GOFLAGS` and `tiers.tier2.env.GOFLAGS`.
If a call shows such a failure, the run applies nothing to that tier and names the failing tests.
All seven calls passed (report line 15), yet `lym config gate --print` shows tier2's `GOFLAGS` still as `-trimpath -p={parallel}`.
The report's reason, that the wall did not move, is not a condition the decision gives.
The summary presents the omission as the writer's own design decision, not as a correction the parent recorded.

### [MEDIUM] Run 7 did not have the hub to itself

**Location:** `docs/research/speed/gate-test-parallel-2026-11-30.md:73`

**Issue:** Run 7 held its slot from 19:06:46.12 to 19:08:14.95 (`20261130T180814Z-tier2-653909.json`).
A tier1 run of `finalize-tier0-merged-scope` held the other slot from 19:06:44.23 to 19:08:39.94, so the two overlapped for all 89 s.
The table's "none" and the "cleanest single figures" sentence (lines 75-76) are wrong for run 7.
In fact every tier2 run had a run beside it.

### [MEDIUM] tier1 gain claimed across unnamed set-up differences

**Location:** `docs/research/speed/gate-test-parallel-2026-11-30.md:10`, also line 81, the summary and the commit message.

**Issue:** The gain is measured against the study's two runs without the flag.
Those runs were made on another tree, with 2 081 tests passed and 565 skipped against 2 088 and 569 here.
They passed `-debug-actiongraph`, and each had a different load beside it.
This branch made no tier1 run without the flag, so no before figure comes from the current code.
The claim names none of these differences.

### [LOW] Run 2 was not beside another run for most of its time

**Location:** `docs/research/speed/gate-test-parallel-2026-11-30.md:77`

**Issue:** Run 2 ran from 18:58:33.7 to 18:59:55.9, 82 s.
Three tier0 runs overlapped it for 34.5, 3.3 and 0.3 s, about 38 s in all, under half its time.

### [LOW] The tier2 package count misstates the set

**Location:** `docs/research/speed/gate-test-parallel-2026-11-30.md:35`

**Issue:** `cmd/lym/tierpurity_test.go:177`, `internal/impactset/tiertests_test.go:20` and `internal/testcover/spawnscan_test.go:114` quote `tiergate.Require(t, 2)` only inside string fixtures.
None of these packages has a tier2 test, so the gate had nothing to leave out.
The 10 packages that ran are every package with tier2 tests, which meets the decision's "every package with tier2 tests".

### [LOW] The claim that no run beside failed names no evidence

**Location:** `docs/research/speed/gate-test-parallel-2026-11-30.md:17`

**Issue:** One run beside a measured run failed: `20261130T180230Z-tier0-120042`, which held a slot from 19:01:23.9 to 19:02:30.7 and overlapped run 4 by 12 s.
Its failure is `--- FAIL: TestCLIForm_EveryCommand (0.00s)` in `cmd/lym`, which load does not cause, so the claim holds.
The report states the claim without this record, and a reader cannot check it.

### [LOW] The research index does not list the report

**Location:** `docs/research/README.md:198`

**Issue:** The speed section lists `gate-cpu-study` and `gate-slot-count-2026-11-30`, each added in the commit that added its report.
This report follows `gate-cpu-study` but adds no line.

## Rejected

- Merge danger `two-way` / `docs`: the diff adds one doc file. The live tier1 config edit is outside the diff, and merging or reverting the branch neither applies nor undoes it, so the call covers what the diff can break.
- An eighth gate call beyond the seven allowed: the repeat without `--no-carry` ran no test, it carried the earlier green result, and the report discloses it. No change to the diff can undo it.
- The causal statements: `fabricengine`'s tier1 test files hold 708 `t.Parallel()` calls, and most `loomcli` tier2 smoke files call none. These support "fabricengine's parallel tests are what gain" and "loomcli's smoke tests ... gain nothing". `-parallel` defaulting to `GOMAXPROCS` is Go's documented behaviour.
- The other figures (tier1 and tier2 tables, slot waits, test counts, 6 264 and 624 passed results, the 6 to 16 s and up to 13 s cuts, the about 18 s difference, overlaps for runs 1 and 3 to 6) match the gate run records.
