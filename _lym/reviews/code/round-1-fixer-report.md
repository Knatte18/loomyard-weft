---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1, commit c0f612145: restored in the `Topology.Add` doc comment of `internal/fabricengine/add.go` the four groups of lines the review named, verbatim from base 31dc1eae. They are the `ErrBranchExists`, `*ErrAdoptLocalCheckedOut` and `*ErrRecordsWorktreeNotPair` refusals, the `*ErrNotLive`/`ErrPairNotLive` refusals, the records-branch refusal under an origin task branch, and the `opts.Parent` fork contract. Every other cut stays.
- F2: in `_lym/landing/summary.md` the Size table now reads the end state of the final tree, not the review's figures, since F1 and F3 change line counts: `internal/fabricengine` production 34 996, test 48 330, Sum 53 940 and 65 796. `lym loom validate-description` passed.
- F3, commit 2912cf3df: deleted the `PushWeftUnaffected` subtest and reworded the file header and test doc line. The commit carries a `Loosened-Check:` trailer. No test was added or had an assertion changed beyond that removal, so no red-check applies.
- Self-check fork lens fix-consistency found the summary's "Two test assertions" bullet stale after F3. It now names three checks, including the removed subtest.

`go vet ./internal/fabricengine` passed. The gate was not run: only comments and one removed subtest changed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, summary bullet "Two test assertions" stale after F3. Fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
