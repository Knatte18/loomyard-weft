---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: docs/research/speed/test-speed-remeasure-2026-12-07/report.md:258
    summary: The loomcli follow-up base miscounts TestParentPush_PlainRunsOnThePrime's steps (17; the code and the logs hold 12) and misplaces its two slow steps, the first of which is the step that makes the board's origin refuse pushes, not a step after it.
    fix: "In report.md's `### internal/loomcli, tier1` section, change `It runs 17 steps one after another over one hub.` to `It runs 12 steps one after another over one hub.` (`internal/loomcli/parentpush_integration_test.go` at `741be8244` holds 12 `f.step` calls in that test, and both after-side tier1 logs report 12 step results). Change the line `the two steps that run after the step that makes the board's origin refuse pushes.` to `the step that makes the board's origin refuse pushes and the step after it.` (`ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` itself calls `f.makeBoardOriginRefusePushes()`). In `_lym/landing/summary.md`'s Findings, change `14 to 15 s of it in two steps that run after the board's origin is made to refuse pushes` to `14 to 15 s of it in the step that makes the board's origin refuse pushes and the step after it`."
  - id: F2
    severity: LOW
    class: consistency
    location: docs/research/speed/test-speed-remeasure-2026-12-07/report.md:21
    summary: "The report and the change description say the two calls of a pair met loads at most 3.4 apart, but calls.tsv's internal/gatecli tier2 pair 1 met 12.33 and 8.83, 3.5 apart."
    fix: "In report.md line 21, change `The two calls of a pair met loads at most 3.4 apart.` to `The two calls of a pair met loads at most 3.5 apart.` In `_lym/landing/summary.md`'s Findings, change `at most 3.4 apart` to `at most 3.5 apart` the same way. If the writer meant to leave failed calls out of the gap, say so in both places instead; with the failed call left out, the largest gap is still 3.4 (`internal/loomcli` tier2 pair 1, 7.92 and 11.34)."
  - id: F3
    severity: NIT
    class: consistency
    location: docs/research/speed/test-speed-remeasure-2026-12-07/report.md:25
    summary: The Findings bullet that breaks the 15 cuts beyond the spread into percentage bands names 12 of them and leaves out internal/loomcli tier2 (16 percent), internal/reedengine tier1 (24 percent) and internal/landingshed (11 percent).
    fix: "In report.md's second Findings bullet, after ``internal/battencli` 33 percent and `internal/gatecli` 23 and 26 percent` add `; `internal/reedengine` at tier1 24 percent, `internal/loomcli` at tier2 16 percent and `internal/landingshed` 11 percent`, so the bands cover every one of the 15 rows the bullet opens with."
---

### [MEDIUM] loomcli follow-up base miscounts the slow test's steps and misplaces its slow pair

**Location:** `docs/research/speed/test-speed-remeasure-2026-12-07/report.md:258`

**Issue:** The report says `TestParentPush_PlainRunsOnThePrime` runs 17 steps.
At `741be8244`, `internal/loomcli/parentpush_integration_test.go` gives that test 12 `f.step` calls, and the two after-side tier1 call logs each report 12 step results.
The report also calls the two 7.2 to 7.5 s steps "the two steps that run after the step that makes the board's origin refuse pushes".
The first of them, `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin`, is the step that calls `f.makeBoardOriginRefusePushes()`, and `ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError` is the one step after it that is slow.
A later step, `ALandingOfADoneRunOriginLacksIsRecordedAgain`, also runs after the refusal and takes 0.00 s.
This section is the base the amended entry asks for, for a follow-up task, so a wrong account of where the 7 s go can send that task looking in the wrong place.
The step times themselves (7.48 and 7.22 s, 7.26 and 7.25 s) match the logs.

### [LOW] The pair load gap is 3.5, not 3.4

**Location:** `docs/research/speed/test-speed-remeasure-2026-12-07/report.md:21`

**Issue:** calls.tsv's rows 76 and 77 (`internal/gatecli`, tier2, pair 1) record loads of 12.33 before and 8.83 after, a gap of 3.50.
The report's Findings and the change description both state "at most 3.4 apart".
The before call of that pair failed and was re-run as `1r`, so the 3.4 may come from leaving out failed calls, but neither text says so.

### [NIT] The percentage bands skip three of the fifteen cuts

**Location:** `docs/research/speed/test-speed-remeasure-2026-12-07/report.md:25`

**Issue:** The bullet opens with "15 show a cut wider than the spread", then gives bands for 12 rows.
`internal/reedengine` tier1 (−23.5%), `internal/loomcli` tier2 (−15.9%) and `internal/landingshed` (−11.0%) appear in none of them, though each is a "yes" in the Per package table.

## Checked and found sound

- Every per-package mean, change, percentage, spread and "beyond spread" verdict in the Per package table, recomputed from calls.tsv's passing rows, matches the table at its rounding.
  The 19 rows, the 15 cuts beyond the spread, the load range 2.9 to 14.0 and the 80 rows all hold.
- Before `2e995d350` is the first parent of `12bd72102`, the first test-speed landing on `main`; after `741be8244` is the review range's merge base.
- Method: two pairs per package at tier1, alternating order; tier2 pairs for `internal/gatecli`, `internal/loomcli`, `internal/reedengine`, `internal/reedcli` and `internal/pairteardown`, the packages whose task or study target was tier2.
  The four spare calls used equal the cap.
  `internal/configsync` holds only `tiergate.Require(t, 0)` tests at both commits, and `internal/loomcore` does not exist at `2e995d350`, so the report's two departures from the entry's method follow from the code and are stated.
- Targets match the 2026-12-06 study's rewrite list, including the tier2 targets of 30 s for `internal/gatecli` and `internal/loomcli`.
- `TestSmokeSwitchDeclinesStencilSeedPass` moved from `tiergate.Require(t, 2)` to `tiergate.Require(t, 1)` in the window; its 2.71 and 2.77 s match.
- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` carries `//lym:only upkeep`.
- Every `internal/gatecli` per-test figure in the follow-up section, after side and before side, matches the call logs, as do the three failure causes and the `internal/reedcli` cleanup failure.
- The preamble follows `docs/research/README.md`'s format; its `by` value names the tool as that format asks, and the repository's own subject is that tool, so it is no tooling-name finding.
- Merge danger `two-way` with blast radius `docs` fits a diff of three documents.

## Rejected

- `internal/pairteardown` tier1 "at its edge": the unrounded change is 0.30 s against a before spread of 0.29 s, so by the report's own definition it is beyond by 0.01 s.
  The report shows both figures and its own note that two runs give a narrow spread estimate, so leaving it out of the 15 is a judgment call, not a wrong figure.
- `TestLoomFailedReedUpRefuses` "at 10.5 s" quotes one of its two before-side calls (10.52 and 11.32 s); the point, that it was the longest before-side test, holds either way.
- The `internal/gatecli` tier2 `1r` before call ran three minutes after its after partner rather than back to back; its load (9.75) is within 0.9 of the partner's, and the report states the re-run.
