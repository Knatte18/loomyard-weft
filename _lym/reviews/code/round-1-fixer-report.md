---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Round 1 fixer-report

F3 is `decision`-class and went to the parent; no ruling on it reached this round.

## Changes

- **F1** (fixed as proposed, commit 851c9e29d, grouped with F4 through `internal/dobbyengine/landnotice.go`).
  The premise holds: `commitDescription` (`internal/loomcli/wiring.go:511-513`) commits `loomengine.LandingDirRel()` into the run's records, and `extractedSubtrees` (`internal/reportengine/landed.go`) restores it.
  - Removed `keepDescription` and its header line from `landingshed/landingrecord.go`, along with its `os` and `logger` imports.
  - Restored `recordLanding`'s early return and doc, and computed `landedDiffEmpty` once, inline.
  - Removed the added doc lines in `landingshed/deps.go`, `lymdirs/dirs.go` and the `shedrun/kept.go` header.
  - Removed `keptDescriptionFileName`, `KeptDescriptionRel`, `KeepDescription` and the `path` import from `shedrun/kept.go`.
  - Dropped the kept-description assertions, the `KeptDir` assignment, the doc line and the `io/fs` import from `TestFinalize_RecordsWhetherTheLandedDiffIsEmpty`.
  - Renamed `RunView.KeptDescription` to `ChangeDescription`, documented as the run's committed change description.
    `battencli/dobbyreads.go` now sets it to `filepath.ToSlash(filepath.Join(loomengine.LandingDirRel(), summaryparser.FileName))`.
    No import cycle results: `summaryparser` imports no internal package, and `battencli` already imports `loomengine` elsewhere.
  - `landNoticeLine` now reads `; its change description is in the run's records as <path>; lym report landed --slug <slug> --extract <dir> restores it`.
    The self-check later added `once the run is archived` to the end of that line.
  - Updated both `TestLandNotices` rows' fixture value and expected line, and the `dobbyengine/doc.go` line.
  - Rewrote `_lym/landing/summary.md`. `lym loom validate-description` passes.
  - The commit's Root-Cause trailer names the real defect.
- **F2** (fixed as proposed, commit 4957ee2d2).
  `orch-role.md` under After landing gains an empty-landing bullet.
  The opening sentence now excepts the always-sent lines, and "That report asks for nothing" became "Any other landing line asks for nothing".
- **F4** (fixed as proposed, in commit 851c9e29d).
  The empty landing's line is now named in the docs of `ClassHandBack`, of `ClassLanding`'s bar clause and of `LandNoticeState.Class`, and in `docs/overview.md`'s hand-back sentence.
- **Red-checks.**
  `TestLandNotices/AnEmptyLandingTellsTheOrchWithTheNoticeOff` and `TestLandNotices/AnEmptyLandingNeverReadAheadOfLandTellsTheOrch` were checked twice.
  - With the suffix branch disabled, both failed on the gate (tier0, 3 failed including the parent test).
  - With the self-check's wording dropped, both failed again.
  - Each break was restored, and `git diff` came back empty.
- **Gate.** tier0 passes on `battencli`, `dobbyengine`, `landingshed`, `shedrun`, `hubevents` and `lymdirs`, and on `dobbyengine` again after the self-check fixes.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: `orch-role.md`'s "Dobby's own lines" routing sentence named only the motif line.
  Fixed as proposed, commit 6a9d3faa6: it now routes the empty landing's line to After landing too.
- fix-consistency LOW and fix-proposal LOW, merged: "the two lines below" in `orch-role.md` was ambiguous.
  Fixed as proposed, commit 6a9d3faa6: the sentence now names a motif run's Sketch line and an empty landing's line.
- fix-proposal, LOW: the line can arrive during teardown, before the archive tag that `lym report landed` lists exists (`fabriccore/teardownchild.go` writes the tag).
  Fixed as proposed, commit e72f9dc5f: the suffix now ends `restores it once the run is archived`, and the test's expected line was updated and red-checked.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
