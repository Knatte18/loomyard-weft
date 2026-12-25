---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: docs/research/csharp-run-trial.md:69
    summary: "Run A's cost per row is left out as lost, but its archive tag holds all eight session usage records, as fault 1 of the same report says of every run"
    fix: "Delete line 69. Add a column A before B in the `## Cost per row` table with: Drift-Expect 0.08, Darn-Write 0.36, Drift-Verify 0.20, Code-Review bouncer 0.13, Code-Review review 0.97, Describe and its review 0.19, whole run 1.93. The source is the `cost_usd` of the files `dotnet/_lym/usage/session-*.json` at the tag `archive/scrub-sentence-end/ec00d1fe17c3` of the `cs` records repository, readable with `git show`. State after `US dollars, from the session usage records` that they are read from each run's archive tag. The range $1.78 to $2.19 at the end of the Go section still holds."
  - id: F2
    severity: BLOCKING
    class: design
    location: docs/research/csharp-run-trial.md:130
    summary: "The report says the records hold no Go run as small as the cs runs, but they hold at least two darn runs with profile light of 30 and 68 changed lines"
    fix: "Replace the sentence on line 130 and the words `The closest ones looked at` on line 131 with a statement that the Go runs below are among the smallest on record, and add these rows, from `lym report timing --since 2026-12-11` on the LoomYard hub: `burler-fix-halt-no-cause`, Go, 30 lines, whole run 9m45s, write 3m53s, review 2m37s, publish and finalize 3m02s; `burler-fix-no-review-on-resume`, Go, 68 lines, whole run 23m30s of which 11m39s active, write 6m57s, review 3m28s, publish and finalize 12m35s. Both ran the darn recipe with profile light, per `run.json` in their archive tags; the line counts are those of the landed commits `ef0b80b14` and `d2661462a`. Keep the two existing rows or drop them."
  - id: F3
    severity: MEDIUM
    class: design
    location: docs/research/csharp-run-trial.md:173
    summary: "Fault 2 cites the line that prints the no-error message, not the code that drops the MSBuild line before it"
    fix: "Replace the second bullet of fault 2 with the places that decide it: the .NET counter hands on no output that belongs to no test, since `vstestCounter.Unparsed` returns nil (`internal/gatecli/counters.go:813`), and `tierFailedRun` falls back to the log's last error line only for a run on the farm (`internal/gatecli/failurereport.go:117-122`, the condition `failed.host != \"\"`). Say that `failurereport.go:424` only prints the resulting message, or drop that reference."
  - id: F4
    severity: LOW
    class: consistency
    location: docs/research/csharp-run-trial.md:109
    summary: "Run D's code-burler-fix call is called carried from an earlier pass, but lym gate report, the named source, counts it as a tier run and not as carried"
    fix: "On line 109 replace `carried from an earlier pass` with `computed scope, ran no test`. `lym gate report` on `cs` gives that call `carried` 0, `partly_carried` 0, `tier_runs` 1, 0 tests and a wall time under a millisecond. Why its scope came out empty is not established; do not state a cause. On line 107, the failed call, the carried tier is tier0 (`carried` 1 there), which the row may say."
  - id: F5
    severity: LOW
    class: consistency
    location: docs/research/csharp-run-trial.md:64
    summary: "C, D and E are said to have landed at 19:40:30, before the landing gate that the report's own table starts at 19:40:34"
    fix: "Replace the sentence on line 64 with: `C, D and E landed together on one landing gate, started at 19:40:34; their Finalize rows ended at 19:40:41, 19:40:45 and 19:40:47.` 19:40:30 is the commit time of the three landed commits, not the time they landed."
  - id: F6
    severity: LOW
    class: consistency
    location: docs/research/csharp-run-trial.md:147
    summary: "The heading of fault 1 says no report reads a run of such a hub, while lym gate report and lym report digest both do"
    fix: "Change the heading to `### 1. The cost, timing and landed-runs reports read no run of a hub anchored in a subdirectory`, which matches the lead on line 15 and the three verbs the section lists."
---

The report's row times, the costs of runs B to E, the landed line counts, the gate-call starts and test counts, and the `lym report cost` figures for Go all agree with the records I read.
Two statements about what the records hold are false, and each one leaves out something the task asked for.

### [BLOCKING] Run A's cost is reported as lost but is on record

**Location:** docs/research/csharp-run-trial.md:69

**Issue:** The task asks for the cost of each row for each run.
The report gives none for run A and says its usage records "were removed with its worktree before they were copied".
The tag `archive/scrub-sentence-end/ec00d1fe17c3` in the `cs` records repository holds `dotnet/_lym/usage/run.json` and eight session files, each with a `cost_usd`.
They sum to $1.93.
Fault 1 of the same report says "The records are there" in the archive tag, so the report also contradicts itself.

### [BLOCKING] Smaller Go runs exist on record

**Location:** docs/research/csharp-run-trial.md:130

**Issue:** The task asks for a comparison with a Go run of about the same size, from existing records.
The report says there is none and compares with runs of 81 and 135 lines.
The LoomYard hub's records hold `burler-fix-halt-no-cause` (30 lines, all in Go files, landed 2026-12-25 19:34) and `burler-fix-no-review-on-resume` (68 lines, all in Go files, landed 2026-12-18).
Both used the darn recipe with profile light, and `lym report timing` returns both.
The 30-line run took 9m45s, against 14m29s for the smallest run the report shows.

### [MEDIUM] Fault 2 names the printing line, not the deciding one

**Location:** docs/research/csharp-run-trial.md:173

**Issue:** The task asks for the place in the code that decides each fault.
`internal/gatecli/failurereport.go:424` prints the message once a failed run has no failure, cause or unparsed line.
The MSBuild line is lost earlier: `vstestCounter.Unparsed` returns nil,
and the fallback to the log's last error line in `tierFailedRun` runs only when the failed run has a farm host.
The first bullet's place, `internal/gatecli/tiers.go:376`, is right.

### [LOW] A gate call labelled carried was not carried

**Location:** docs/research/csharp-run-trial.md:109

**Issue:** `lym gate report` on `cs` counts the call at 19:39:13 as a tier run with 0 tests and no carried tier.
A carried tier would count under `carried`, as tier0 of the call at 19:38:47 does.

### [LOW] The landing time precedes its gate

**Location:** docs/research/csharp-run-trial.md:64

**Issue:** The three commits carry the time 19:40:30, but the landing gate for the batch started at 19:40:34, as the gate table says.
The runs' status histories end Finalize at 19:40:41 (C), 19:40:45 (D) and 19:40:47 (E).

### [LOW] The heading of fault 1 claims too much

**Location:** docs/research/csharp-run-trial.md:147

**Issue:** `lym gate report` supplies the report's own gate table, and `lym report digest` lists all five runs on `cs`.
The fault holds for the three verbs the section names, which I ran on `cs` with the results it describes.

## Rejected

- The two references of fault 1, `runs.go:269` and `cost.go:265`: both readers do pass the anchor-relative path to a read from the tree's root.
- The farm cause: the report marks it as likely and untested.
- The 30-minute wait at Drift-Verify: it matches the default of `drift.judge_parent_timeout_min`.
- The preamble and the index entry: both follow the index's rules, with status `open`.
- Not checked: the 22 to 29 seconds each parent answer took, and the wording of those answers.
