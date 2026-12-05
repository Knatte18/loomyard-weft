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
---

# Fixer-report, round 1

## Changes

- F1 (commit 7dd2cba45): deleted `glossaryTerms` and `TestCoreGlossaryTermsAreInTheFullGlossary` from `internal/heddleengine/shipped_test.go` and restored its file header.
  Dropped the test's bullet from `_lym/landing/summary.md`. No test was added or changed, so no red-check applies.
- F2 and F4 (commit 51bb7a269, one group because both change `glossary-core.md`):
  - `glossary.md` gains the line that a change to a term with a core line changes that line too.
  - `glossary-core.md` extends the settled-term rule to "and to this list too when it is in everyday use".
  - The autonomy line's banned words now read "Never: autopilot; for `full`, never unattended mode or overnight mode."
  - `summary.md` got the matching byte figure (2084), the two-lines wording for `glossary.md` and the `full` mark in the design note; `lym loom validate-description` accepts it.
- F3 (commit 40c74e3fc): `resolvePersistentPreRun` in `internal/heddlecli/cli.go` skips hub resolution for `glossary` only when its parent is the heddle group. Its doc comment still fits.

`lym gate test ./internal/heddlecli ./internal/heddleengine` passed on tier0 (142 passed, 0 failed, 4 skipped), and `lym loom lint-comments` was clean before the commits.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings; left unchecked the Discussion stencil's marker note, which lives outside this repository.

## Disputed

None.

## Deferred

None.

## Rulings

None.
