---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: docs/research/speed/loomcli-tier1-remeasure-2026-12-07/report.md:45
    summary: "\"That sum is about 160 s on both sides\" holds for the after side (mean 163.8 s) but not the before side (mean 175.9 s); the change description and commit message repeat \"about 160 s\""
    fix: "In report.md line 45, replace \"That sum is about 160 s on both sides\" with \"That sum averages 176 s before and 164 s after, a 12 s gap inside either side's spread of 43 s and 58 s\". In _lym/landing/summary.md, Findings bullet 3, replace \"About 160 s of test work\" with \"About 160 to 175 s of test work\". The commit message is not editable by the fixer and is left as it is."
  - id: F2
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:13
    summary: "The change description says the two 7 s steps of TestParentPush_PlainRunsOnThePrime now take under 1 s; in call 4 ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin took 1.03 s"
    fix: "In _lym/landing/summary.md, Findings bullet 2, replace \"now take under 1 s\" with \"now take 1.0 s or less\", the wording report.md line 77 already uses."
  - id: F3
    severity: LOW
    class: consistency
    location: docs/research/speed/loomcli-tier1-remeasure-2026-12-07/calls.tsv:1
    summary: "report.md says the data of every call is in calls.tsv, but the step and flow figures it quotes (6.4 to 10.3 s, 68 to 99 s, 5.1 to 8.9 s, 3.3 s, steps summing to 4 to 7 s, 7.3 to 7.8 s) come from -v output the branch does not hold, so a reader cannot recompute them"
    fix: "Add columns to calls.tsv, one value per call row, taken from the -v outputs in .scratch/m/{b1,a1,b2,a2,b3,a3}.out: finalize_sum (sum of top-level TestFinalizeQueue_* and TestFinalize_IndexRow* times; after rows 79.76, 98.80, 67.75), longest_finalize_flow (after rows BisectsAFailedBatch 7.54, BatchLeavesOutRuns 10.30, BatchLeavesOutRuns 6.38), plain_steps_sum and plain_step_max (the 12 TestParentPush_PlainRunsOnThePrime steps; after rows 5.84/0.86, 6.75/1.03, 4.47/0.52), and the two named slow steps' times (before rows 7.77/7.36, 7.83/7.63, 7.31/7.29) and the batch-leaves-out step (b1 4.89, a1 5.96, b2 8.66, a2 8.94, b3 6.22, a3 5.13). Recompute the before-side columns from the b*.out files the same way. Then add a line to the report's Method section naming those columns. If the fixer would rather not widen the table, reword report.md line 34 to say calls.tsv holds the per-call package figures and that the step and flow figures were read from each call's -v output, which is not kept."
  - id: F4
    severity: NIT
    class: consistency
    location: docs/research/speed/loomcli-tier1-remeasure-2026-12-07/report.md:39
    summary: "The pair gap and the gap between means are computed from the rounded table values: from calls.tsv the largest pair gap is 32.968 - 16.831 = 16.1 s, not 16.2, and the means differ by 31.14 - 21.51 = 9.6 s, not 9.7"
    fix: "In report.md line 39, change \"by 0.7 to 16.2 s\" to \"by 0.7 to 16.1 s\"; in line 40, change \"as wide as the 9.7 s between the two sides' means\" to \"as wide as the 9.6 s between the two sides' means\"."
---

### [LOW] The summed test time is not about 160 s on both sides

**Location:** docs/research/speed/loomcli-tier1-remeasure-2026-12-07/report.md:45
**Issue:** From calls.tsv, the before side's sums are 200.18, 157.22 and 170.40 s (mean 175.9 s), and the after side's are 166.72, 191.42 and 133.36 s (mean 163.8 s).
"About 160 s on both sides" describes the after side only.
The conclusion that the sums show no clear cut still holds, since the 12 s gap is inside both sides' spreads, but the figure as written misstates the before side.
The change description's "About 160 s of test work" repeats it.

### [LOW] The change description says the two slow steps now take under 1 s

**Location:** _lym/landing/summary.md:13
**Issue:** In call 4 (`.scratch/m/a2.out`), `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` took 1.03 s.
The report's own "1.0 s or less" fits that value; "under 1 s" does not.

### [LOW] Step and flow figures cannot be recomputed from the committed data

**Location:** docs/research/speed/loomcli-tier1-remeasure-2026-12-07/calls.tsv:1
**Issue:** report.md line 34 says the data of every call is in calls.tsv.
The step-level and flow-level figures in Findings and in the two sections after Method come from the `-v` output of each call, which is only in the session's scratch directory and is not committed.
I recomputed them from that output and they are correct, but once the scratch directory is gone no reader can recompute them from the branch.

### [NIT] Pair gap and means gap rounded from the table rather than from calls.tsv

**Location:** docs/research/speed/loomcli-tier1-remeasure-2026-12-07/report.md:39
**Issue:** From the unrounded figures in calls.tsv, the largest pair gap is 16.137 s and the gap between the means is 9.62 s, which round to 16.1 and 9.6.
The report gives 16.2 and 9.7, the values the rounded table gives.

## Review notes

The diff adds one study under `docs/research/speed/` with its call data, adds its index entry, and updates the 2026-12-07 test-speed study's preamble and index outcome.
It makes the change the amended entry asks for: six calls of the named command, interleaved before, after, before, after, before, after, a load recorded for each, package wall and summed test time both compared, and the work-bound finding the parent's added entry asks for, with no further split and no second batch.

Checked and holding:

- Measured revisions.
  calls.tsv and report.md both name `9ad177766` as the after side.
  The Method section states the difference from `83b144d63`: `0fe00c12c` is the only commit in `83b144d63..9ad177766` that touches `internal/loomcli`.
  Its added test, `TestArm_WorktreeFileVerbsFromTheRecordsSibling`, took 0.15 to 0.29 s, and the after side ran 9 more tests (2265 against 2256), so it adds work to the after side and can only understate the cut.
  It also edits two existing test files, which the report does not mention; that has no effect on the timing.
  No commit in `239b08d26..83b144d63^` touches `internal/loomcli`.
- Load and interleaving.
  Each call's load in calls.tsv matches the 1-minute load average taken before that call in `.scratch/m/*.load`, and the times show the six calls ran back to back.
- Figures checked against calls.tsv and the raw `-v` outputs.
  Test time ranges, sum ranges, slowest-test ranges, the 9.6 s after-side spread, the 6.4 to 10.3 s longest queued-Finalize flow on the after side, the 68 to 99 s Finalize sum (48 to 52 percent of the summed time), the 5.1 to 8.9 s batch step, the 3.3 s cap on other queued-Finalize steps (largest 3.21 s), and the 4 to 7 s step sums are all correct.
  F1, F2 and F4 are the exceptions.
- Work-bound conclusion.
  The after side's slowest test, 9.0 to 12.9 s, is below the package's 16.8 to 26.5 s, so no serial flow sets the time.
  The gate's tier1 runs with `-parallel=12` on a 12-core machine (`nproc` 12; README entry `gate-test-parallel-2026-11-30`), and with about 164 s of summed test time at a load of about 12, a package time above 13.7 s (164 s divided by 12) follows.
  The evidence supports the claim as worded.
- Earlier study.
  `TestParentPush_PlainRunsOnThePrime` runs 12 `f.step` scenarios one after another over the one hub `newRunsFixture` builds (`internal/loomcli/parentpush_integration_test.go:317`), and the two named steps took 7.29 to 7.83 s on the before side, as the report says.
  The earlier report's body is left unchanged, and its preamble and index outcome both carry the update, as `PATTERN-research-preamble` requires.
- Tooling names.
  This repository is the tooling's own source, and the README already names tasks and gates in the same way, so these names are the repository's own subject.
- Merge danger.
  The diff changes only documentation and a data file that no binary reads, so `two-way` with blast radius `docs` holds.
