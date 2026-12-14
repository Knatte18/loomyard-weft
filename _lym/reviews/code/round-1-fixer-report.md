---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The hash tail is as proposed. The test slugs are not: the proposed `measure-gate-time-per-package-ab` cuts to `measure-gate-ti`, which ends in no hyphen, so no row would pin the hyphen trim. The rows use `measure-timing-per-package-of-ab` and `-cd`, whose cut ends in a hyphen."
  - id: F2
    disposition: fixed
---

## Changes

- `internal/darnengine/spec.go`: `followupNoteSlug` puts the first 6 hex digits of the task slug's SHA-256 (`followupNoteHashDigits`) before `-decisions` when it cuts a slug (F1).
  The cut steps back to a rune boundary (F2).
- `internal/darnengine/doc.go`: states the hash of a cut slug.
- `internal/darnengine/spec_test.go`: the long-slug row expects the hashed note slug.
  A sibling row, with a slug that shares the cut, expects its own note slug and not the first one.
- `_lym/landing/summary.md`: states the hash and the rune boundary, and drops the open risk on the prefix clash.
  `lym loom validate-description` passes.

Commits: `907be7a3b` (F1, F2), then the F1 test-slug commit that follows it.

Red-checks, each through `lym gate test --tier 0 ./internal/darnengine -- -run 'TestDarnSpec$' -v`:

- With the old cut in `followupNoteSlug`, both long-slug rows of `TestDarnSpec` failed, each missing its expected note slug.
- With `strings.TrimRight` removed, on the final test slugs, both rows failed the same way.

F2 has no test, as the review asked.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: no row exercised the hyphen trim after the hash tail. Fixed, by the change of test slugs above.
  The assertion it covers is restored, so no `Loosened-Check` trailer is added.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
