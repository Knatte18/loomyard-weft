---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: docs/research/speed/test-time-remeasure-2026-12-06/report.md:224
    summary: The report says loomcli's quickest tier1 run was beside another gate run at load 4, but its quickest tier1 run is the second alone run, 25.2 s, and the beside run at load 3.9 took 28.6 s.
    fix: "In report.md line 224, replace the clause with what calls.tsv shows: loomcli's tier1 runs took 25.2 and 32.5 s alone and 28.6 and 59.2 s beside, so its beside run at load 3.9 (28.6 s) was quicker than one alone run at load 38.2 (32.5 s). Keep the point that slots held do not order the times, and drop the word quickest."
  - id: F2
    severity: MEDIUM
    class: scope
    location: docs/research/speed/test-time-remeasure-2026-12-06/report.md:91
    summary: "The task asks that the report end with the ranked rewrite list and a separate list of fixed-cost cuts, but the ranked list sits at line 91 and the cut list at line 191, followed by the gatecli/loomcli section and two data tables."
    fix: "Reorder report.md so the last two sections are the ranked list (`## Packages worth a fabricengine-style rewrite`, with its notes and the `Left out:` list) and then the cut list (`### What could be cut` lifted out as its own `## What in the gate's fixed cost could be cut` section, kept separate from the rewrite list). Move `## Spread over two runs` and `## Every package with 3 s or more of wall` above them, for example right after `## Machine and load`, together with `## The gate's fixed cost` (minus its cut list) and `## Why folding gatecli's and loomcli's tests showed no gain`. Update the anchor link on line 34 if a heading changes."
  - id: F3
    severity: LOW
    class: consistency
    location: docs/research/speed/test-time-remeasure-2026-12-06/report.md:309
    summary: The report says packages.tsv covers 245 packages, but it has 246 data rows, the same as the 246 distinct packages of the first run in calls.tsv. The change description repeats 245.
    fix: In report.md line 309, change `all 245 packages` to `all 246 packages`; in `_lym/landing/summary.md` line 32, change `holds all 245` to `holds all 246`.
  - id: F4
    severity: LOW
    class: consistency
    location: docs/research/speed/test-time-remeasure-2026-12-06/report.md:22
    summary: "The report says the 2026-11-27 study gave a tier1 median of 12.0 s for wall less test. That study gives quartiles of 10.6, 11.8 and 13.2 s (its report line 134), so its median is 11.8 s; the 12 s is its rounded 'about 12 s' figure."
    fix: "In report.md line 22, change `had a median of 12.0 s then` to `had a median of 11.8 s then`. In the change description (`_lym/landing/summary.md` line 13), change `from a median of 12.0 s` to `from a median of 11.8 s`. Line 155 of report.md (`about 12 s per tier1 call`) matches the earlier report and stays."
  - id: F5
    severity: NIT
    class: consistency
    location: docs/research/speed/test-time-remeasure-2026-12-06/report.md:164
    summary: "With 14 tier2 calls there is no single middle value. The table gives the lower of the two middle values as the median: 1.82 for wall less test, where the mean of 1.82 and 2.15 is 1.98, and 0.7 outside the tier run, where the mean is 0.75."
    fix: "In report.md line 164, change `0.31, 1.82, 7.66` to `0.31, 1.98, 7.66` and `0.6, 0.7, 1.2` to `0.6, 0.75, 1.2`, or add one Method bullet saying an even count's median is its lower middle value."
  - id: F6
    severity: LOW
    class: design
    location: docs/research/speed/test-time-remeasure-2026-12-06/report.md:277
    summary: "'Which costs more' puts the whole gap between a test's quickest and slowest run (825.1 and 321.2 s) down to load from other work. But the six runs it compares mix tier1 and tier2 calls, and a tier2 call also runs the package's own tier2 tests alongside the tier1 ones. The report does not name this difference."
    fix: "In report.md, under the rig-time table (after line 272) or in `### Which costs more` (line 277 onward), add a sentence naming the difference: the slowest run of a test may be a tier2 call, where the package's own tier2 tests run beside it. Back the conclusion with the tier1-only figures the report already holds, for example the six-farm-test table (3.3 to 78.4 s within tier1) and loomcli's tier1 spread of 25.2 to 59.2 s. Unverified: whether the package's tier1 and tier2 tests call t.Parallel and so overlap within one call. The -v logs of the runs are not committed, so I could not check it."
---

### [MEDIUM] loomcli's quickest tier1 run was not beside another gate run

**Location:** `docs/research/speed/test-time-remeasure-2026-12-06/report.md:224`

**Issue:** From calls.tsv, loomcli's tier1 runs were: run 1 at 28.62 s, load 3.89, one slot held; run 2 at 59.23 s, load 19.35, one held; alone1 at 32.51 s, load 38.20, none held; alone2 at 25.24 s, load 18.23, none held.
The quickest run is alone2, not the beside run at load 4.
The sentence backs the claim that load, not slots held, drives the times, so it should rest on figures that are right.

### [MEDIUM] The report does not end with the ranked list and the fixed-cost cut list

**Location:** `docs/research/speed/test-time-remeasure-2026-12-06/report.md:91`

**Issue:** The amended entry says "The report ends with a ranked list of the packages worth a fabricengine-style rewrite … and a separate list of what in the gate's fixed cost could be cut."
Both lists are in the report, but neither ends it.
The ranked list is the third section and the cut list sits inside `## The gate's fixed cost`.
Below them come the gatecli/loomcli analysis, `## Spread over two runs` and the 65-row package table.

### [LOW] packages.tsv holds 246 packages, not 245

**Location:** `docs/research/speed/test-time-remeasure-2026-12-06/report.md:309`

**Issue:** `packages.tsv` has 247 lines: a header and 246 rows, with no duplicate package.
The first run in `calls.tsv` covers 246 distinct packages.
The report and the change description both say 245.

### [LOW] The earlier study's median is 11.8 s, not 12.0 s

**Location:** `docs/research/speed/test-time-remeasure-2026-12-06/report.md:22`

**Issue:** `test-time-measure-2026-11-27/report.md` line 134 gives tier1 wall less test as "min 7.3 s, quartiles 10.6, 11.8 and 13.2 s".
Its findings round this to "about 12 s".
The new report calls the figure a median of 12.0 s, which is neither of those.
The other quoted figures check out: 72 of 82, fabricengine at 142.3 s and fabriccli at 22.9 s from 2026-11-27, and 24 tests with 64 builder calls from the fabric redesign report.

### [NIT] Tier2 medians use the lower middle value

**Location:** `docs/research/speed/test-time-remeasure-2026-12-06/report.md:164`

**Issue:** Sorted, the 14 tier2 wall-less-test values have 1.82 (standalonegeom) and 2.15 (pairteardown) in the middle.
The usual median is 1.98.
The tier0 (235 calls) and tier1 (99 calls) medians are odd-count values and match: 0.57 and 0.79.

### [LOW] The quickest-to-slowest gap mixes tier1 and tier2 runs without saying so

**Location:** `docs/research/speed/test-time-remeasure-2026-12-06/report.md:277`

**Issue:** The rig-time table takes each test's quickest and slowest time over "the six tier1 and tier2 runs of each package" and calls the difference load from other work.
A tier2 call differs in set-up from a tier1 call because it also runs the package's tier2 tests.
The conclusion probably holds anyway, since the tier1-only spreads in the farm-test table are as wide.
But the claim, as written, rests on a set-up difference it does not name.
The "at most" bound itself is sound as stated: each test's rig time is capped at the rig's cost in the quickest run of the cheapest test that builds it, and never more than the test's own quickest run.
825.1 and 321.2 are the slowest sums less the quickest sums, and the 9 and 6 times are 825.1/87.5 and 321.2/55.5, rounded.

## Verdicts on the focus items

- **`--host local` against the record's call:** not a defect.
  The flag exists (`lym gate test --help`: "where the call's tier runs go, auto, local or farm").
  It keeps tier2 calls on the measured machine, which the record's per-package comparison needs.
  The report's Method and the change description both state it.
  It changes where a call runs, not what the record asks to measure, so neither a trailer nor a record entry is needed.
- **Repeat rule:** met.
  The ten packages with the largest summed first-run wall in calls.tsv are gatecli, loomcli, cmd/lym, reedcli, areacli, fabriccli, reedengine, battencli, beamcli and pairteardown, the run-2 set exactly, with 26 calls.
  The two extra alone runs each for gatecli and loomcli serve the record's alone-against-beside ask.
  The nine `-run=^$` calls serve the fixed-cost ask.
- **Required content:** present.
  calls.tsv holds per-package, per-tier test, wall, slot wait, the load at the start of each call and the slowest tests, and build share follows from those columns.
  packages.tsv holds test counts and builder calls.
  The report has the fixed cost by step, the rigs-against-load section with a stated winner, the ranked list with now and target, and the cut list.
  The ordering is F2.
- **Figures checked against the data, all matching:** 387 calls, 46 waits totalling 2,485 s with the longest 357.1 s, tier counts 235/99/14, 35 of 99, tier1 median 0.79.
  Also: the load ranges for every row of the load table and 37 tier1 calls above 25, slot readings 106/261/19 with one missing, first-run tier totals 293.8/114.8, 703.1/543.0 and 438.1/398.9, 65 packages at 3 s or more, and gatecli's beside-to-alone median ratio of 1.41.
  For lymbin, I count 19 tier1 packages that import it, plus `internal/testkit/lymbin` itself, which makes the report's 20.
- **Builder-call method:** reproduces 24 tests and 64 builder calls for `internal/fabricengine`, and 196/76 for gatecli, the same as packages.tsv.
- **Tooling names:** the `by:` line follows the sibling reports' form (`<task>, darn writer on <model>`).
  `lym gate test`, tiers, `//lym:only` and gate keys are this repository's own subject.
  Neither the report nor the change description names the board, the Sketch or the decision record.
- **Repository rules for docs:** the preamble has the five fields, `status: open` and an outcome opening "open;".
  The index entry is in shape and placed in date order after the fabric redesign entry.
  The 2026-11-27 preamble needs no change, since this study does not act on, decline or replace that one's outcome.
- **Merge danger:** the diff is docs only: one README line pair and three new files under `docs/research/`.
  A `two-way` door with blast radius `docs` is right.
- **Commit message:** its figure of 387 runs and "No code changes" match the diff.
  It has no trailers, and none is needed.

## Focus departures

- "the `-run=^$` fixed-cost calls' step table comes from log lines and the action graph the report names": not checked.
  The `-vv` logs and `-debug-actiongraph` output are not committed and the scripts are not either, so the step table cannot be rebuilt from the diff.
  calls.tsv shows the nine `c1`–`c3` calls with no slowest tests, which fits `-run=^$`.
- "check the tsv holds a sign that no call was carried or cached": calls.tsv has no explicit carried-or-cached column.
  Every non-fixed-cost call has a non-zero test time and named tests with `-v` timings, which a carried pass or a `(cached)` result would not give.
  I count that as enough evidence and raise no finding.
