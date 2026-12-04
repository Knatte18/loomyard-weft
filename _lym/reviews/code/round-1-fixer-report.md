---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed text says the earlier record `20261204T083801Z-tier2-2011306` holds no `sent_dependencies` and names no missing package. That is false: the record lists thirteen packages, and the later record lists those and `Microsoft.TestPlatform.ObjectModel@17.12.0`. The report states that difference instead, with the same limit that no run under the new binary restored without the package."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed `built over an existing build` is not in the local log, which prints the up-to-date restore line and each project's `->` line and says nothing about an earlier build. Both sites say only that the local run found every project up to date for restore."
---

## Changes

Commit `91604676b` (F1, F2, F3):

- `docs/research/farm-csharp-offline-proof.md`: renamed the heading to `## The package the change adds` and added the earlier failing farm record with the inference at the strength the records carry (F1).
  Replaced the claim that the farm had no feed to fall back on with the claim that the run could not reach nuget.org (F2).
  Reworded the wall-times bullet (F3).
- `_lym/landing/summary.md` (not committed here): replaced the sentence saying the report proves `83c515604` works with one saying the restore that failed with `NU1301` before it succeeds after it, naming the earlier record (F1).
  Reworded the **Wall times.** bullet (F3).
  `lym loom validate-description` passes.

Commit `553ac3d85` (self-check): the report now says what `sent_dependencies` lists, calls the passing run the later record or call where "the farm record" had become ambiguous, and wraps the long wall-times line.

No test was added or changed, so there was nothing to red-check. The round changed only prose, and no gate was run.

## Self-check

- fix-code-correctness, LOW ("the farm record" ambiguous after the earlier record is introduced): fixed.
- fix-consistency, LOW (wall-times line over 120 characters): fixed.
- fix-proposal, LOW (`sent_dependencies` meaning omitted, which the F1 inference depends on): fixed. The meaning was checked against `internal/gateslot/runlog.go:106`.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
