---
dispositions:
  - id: F2
    disposition: fixed
---

## Changes

- F2, commit `5356f5d66`: `TestReadJUnitResults` in `internal/gatecli/junit_test.go` gains a `ClassParametrized` row for `testdata/junit/class-parametrized.xml`.
  It expects counts `{discovered: 3, passed: 2, failed: 1}` and one failure, `tests.test_halves.TestHalves.test_halves_evenly[3]`, with the seven lines the review listed.
  The recording is unedited.
  The two facts the review marked unverified held: `nonEmptyLines` trims leading whitespace, and all seven lines are kept.
- Red-check of `TestReadJUnitResults/ClassParametrized` (tier0): with `junit.go:98` joining classname and name by `/` instead of `.`, the row ran and failed with a failures mismatch (run `20261206T170824Z`).
  The edit was restored, and `git diff` showed only the test change.
  Comment lint returned ok.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None. The review's F1 is `decision`-class and held by the parent, so this report leaves it out.

## Rulings

None.
