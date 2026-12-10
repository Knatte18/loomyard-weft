---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 2 fixer-report

## Changes

- **F1** (fixed as proposed, Choice A), commit `e5b7ce799`:
  - `internal/dobbyengine/tidy.go`: `countLandings` adds a landing to `LandedSinceDescribe` only when `landedIntoOwnBeam` reads the run's parent as the dobby's own beam.
    A landing into a root-driven beam the dobby drives counts toward the tidy alone.
    A parent that does not read is logged and the landing is not described, so one broken run never holds up the tidy count.
  - `internal/dobbyengine/loop.go`: new seam `Deps.RunParent`, the plain parent rather than the driver.
    `describes()` in `internal/dobbyengine/describe.go` now requires it.
  - `internal/beamcli/dobbydeps.go`: a beam dobby wires `deps.RunParent = parents.Of`.
    The answer is cached, since the same tick's landing read resolved each slug already.
  - `internal/dobbyengine/doc.go`: the description-rewrite bullets say that only landings into the dobby's own beam are described and that no dobby rewrites a root-driven beam's description.
  - Tests: `TestDescribeStep` gains the subtest "a landing into another beam, or whose run's parent does not read, counts for the tidy and is not described", with rows `IntoDrivenBeam` and `ParentUnreadable`.
    `TestRun_DescribeFailureLeavesTheTidyRunning` and `TestRun_NoPassWhileAMoveStands` wire `RunParent` alongside the describer seams.
  - `_lym/landing/summary.md`: the `Two gaps` bullet now names one gap, the describer for a root-driven beam.
    It drops the Beam-Await sentence that the previous round's F6 fix closed, and says a self-driven beam's describer counts only landings into that beam.
    `lym loom validate-description` passes.
  - The fork self-check confirmed that `hubgeom.ParentOf` returns the beam slug, which `Of` passes through, so it compares with `geom.Slug`.
    The review had named this as unverified.
- Red-check: with the own-beam filter removed from `countLandings`, both rows of the new subtest failed through the gate.
  `IntoDrivenBeam` got `[m1 r1]` and wanted `[m1]`; `ParentUnreadable` got `[m1 r1]` and wanted `[]`.
  The filter was restored and `git diff` came back empty.
- Gate: `lym gate test ./internal/dobbyengine ./internal/beamcli` passes at tier0.

Choice B, a describer per driven beam, is not built.
The gap stays recorded as a follow-up in the change description; the parent may order it as its own change.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
  It noted `docs/overview.md:955`, which predates this fix and is out of scope.
  The change description records the describer gap.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
