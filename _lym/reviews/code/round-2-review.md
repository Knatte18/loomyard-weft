---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: scope
    location: docs/research/speed/gate-test-parallel-2026-11-30.md:122
    summary: "The flag now sits in both tiers' GOFLAGS (hub config commit 50f399e96d at 19:20 set tier2, after 97438ac6e0 set tier1), and the report's `## Change` says both tiers take it, but the change description `_lym/landing/summary.md` still says tier2 is not set yet and asks the operator or hub orch to run the set command, so the description disagrees with the report and with `lym config gate --print`."
    fix: "In `_lym/landing/summary.md`, replace the two tier2 lines under the config-edit list (\"- tier2 is **not set yet**, since the write is refused from a task session.\" and the following line with the `lym config gate --set 'tiers.tier2.env.GOFLAGS=...'` command) with one line: \"- tier2 is set: `-trimpath -p={parallel} -parallel=12`.\" Leave the tier1 line and the rest of the description as they are. The report itself needs no change: its `## Change` section at lines 122-126 already names both tiers' GOFLAGS as `lym config gate --print` shows them."
prior:
  - id: F1
    status: open
    answer: The flag is applied to tier2 in the hub config and the report names both tiers; only the change description still says tier2 is pending, carried as F1.
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
---

### [MEDIUM] Change description still says tier2 is not set

**Location:** `docs/research/speed/gate-test-parallel-2026-11-30.md:122` (fix site `_lym/landing/summary.md`, the config-edit list)

**Issue:** `lym config gate --print` shows `tiers.tier2.env.GOFLAGS: '-trimpath -p={parallel} -parallel=12'`.
The hub config history shows tier1 set by `97438ac6e0` (19:08:53) and tier2 by `50f399e96d` (19:20:27).
The change description was written at 19:17 and still reads "tier2 is **not set yet**", with a command for the operator or hub orch to run.
The report's `## Answer in brief` and `## Change`, and commit `9e2ebf813`'s message, all say both tiers take the flag, which matches the decision record's rule and the config.
The change description is the one place left that disagrees.

## Checked and found sound

- **Tier outcome.** The decision record's rule (apply the flag to a tier unless a call shows a failure the flag causes) gives both tiers.
  The report's answer in brief, its reading and change sections, commit `9e2ebf813` and the config all agree on both tiers.
- **Load beside runs.** I recomputed each overlap from the `slots_held`/`start` and `end` fields of the gate run records under the hub's gate run directory.
  Every row of the table matches to the second: run 1 none; run 2 tier0 34.5 s and 3.3 s (plus a 0.3 s tier0 overlap, rightly too small to list); run 3 tier0 46.9 s and tier1 36.4 s; run 4 tier1 76.4 s and tier0 11.8 s; run 5 tier1 46.6 s and tier2 33.5 s; run 6 tier2 29.8 s and tier0 4.3, 2.5 and 22.8 s; run 7 tier1 88.8 s.
  The only failing record beside a measured run is `20261130T180230Z-tier0-120042`, whose log carries `--- FAIL: TestCLIForm_EveryCommand` and `Long is 2114 bytes; the cap is 2000`, as the report says.
  The tier1 and tier2 config writes came after run 7 ended (19:08:14), so the flag reached no run beside the measured ones.
- **Figures.** Every wall, slot wait and per-package time in both tables matches the run records and the `ok` lines in the run logs.
  Test counts are 2 657/2 088/569 for tier1 and 1 678/312/1 366 for tier2.
  Runs 4 and 6 passed `-parallel=12`, and runs 5 and 7 did not.
  The derived figures hold: 6 264 and 624 passed results; 6 to 16 s off `reedengine`; up to 13 s off `reedcli`; runs 2 and 3 about 18 s over run 1.
- **Comparisons.** The tier1 gain names its before figures (121 and 112 s, `fabricengine` 105 and 115 s) and every set-up difference.
  Those differences are the earlier tree with 2 081/565 tests, `-debug-actiongraph=<file>` and the runs beside the study's calls 1 and 3, all as `docs/research/gate-cpu-study.md` records them.
  The tier2 no-change claim gives all four walls.
- **Counts and index.** The tree holds `tiergate.Require(t, 2)` in 13 packages.
  The tier2 command ran 10 of them, and the other three hold it only in string fixtures at the cited lines.
  The `docs/research/README.md` line describes the report as it reads now.

## Rejected

- Commit `059f7a1f9`'s message still says "so only tier1 takes the flag" and gives the tier1 gain without its set-up differences.
  Commit `9e2ebf813` in the same range states both tiers and names the differences, so the range's last word is correct, and rewording `059f7a1f9` needs a history rewrite.
  This round is incremental and it is no BLOCKING defect on a changed hunk, so it is not raised.
