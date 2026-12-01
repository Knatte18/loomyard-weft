---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The trailer names runs.go and timingwaits.go only, not timing_test.go as proposed: with the allowlist entry removed, the import scan rejected those two files and no test file."
---

## Changes

- F1, F3 (05cc4edde): `gatherBatch` records the batch wait only once it has slept. `TestGatherBatch` gains a moving-clock row and a row for a recipe with no review row.
- F2, F4 (4746fffc7): the finished-pair-branch row of `TestComputeTiming` carries a landing wait record, and a new row covers a record that does not decode.
- F5 (4ace8673a): new subtest for the stretch told when the lock wait ends without the lock.
- F6 (7e9577bd1): `BatchWaitMin` field doc names the last-review-row rule.
- F7 (b426ed2f6): empty commit carrying the `Loosened-Check:` trailer for reportengine's allowlist.

The `lym gate test ./internal/landingshed ./internal/reportengine` run passed (1153 passed, 0 failed, 5 skipped).

### Red checks

Each failed with the code it covers broken, and the code was restored before the commits.

- `TestGatherBatch/NoRecordWhenNothingIsDueUnderAMovingClock`: before the F1 fix, it found a `landing_batch` record. This also confirms the premise the review marked unverified.
- `TestGatherBatch/WaitsForRunOfRecipeWithNoReviewRow`: with `pastLastReview` rejecting an empty `LastReviewRow`, it waited 0s instead of 5m5s.
- `TestComputeTiming`, finished-pair-branch row: with `readLandingWaits` removed from `selectPairRuns`, `donelive` had `parent_lock` 0 instead of 60. `wantWaits` treats kinds absent from its map as zero.
- `TestComputeTiming`, undecodable-record row: with the decode finding dropped, it found no findings instead of one.
- `TestParentGuard_EnsureTakesFreeLockAndWaitsBehindAnother`, new subtest: with `endStretch` called only on a granted lock, it saw no stretch.
- F7 measurement, `TestToldGeometryInvariant_AllowlistOnly`: with the entry removed, it rejected the import in `runs.go` and `timingwaits.go`.

## Self-check

No fork reported a finding.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
