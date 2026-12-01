---
dispositions:
  - id: F1
    disposition: deferred
    reason: "Which net-line figure the entry means (landed commit +162, giving -115, or review range +324, giving +47) is the parent's call. The review says the code is complete under the first choice and that the second needs 48 more cut lines it could not show exist. Nothing was changed."
  - id: F2
    disposition: fixed
---

## Changes

- F2, `ad0f12705` and a follow-up commit: `TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs` now checks, for every row, that the records store's HEAD is still at `before` after the refused read.
  The doc comment says so.
  Three `Loosened-Check` trailers name the removals no test still holds: the pull refusal's `WeftPulled` false, the origin marker-change subtest's unchanged heads, and the diverged Bolt pull's seed-restore row.
  A fork found the first trailer's 34 was the hunk's net.
  The follow-up commit's trailer gives the 37 removed lines.
  The seed-restore figure of 7 lines is an estimate from the collapsed table in `fc1308f0b`, not an exact count.
- Gate: `lym gate test ./internal/fabricengine --tier 1 -- -run TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs` passed, all four rows ran.
- Not red-checked: the HEAD assertion.
  A refusal that moves the records branch cannot be produced without rewriting the refusal code in `internal/fabriccore/recordslayout.go`, and the error-text check runs first.
  The assertion is unshown to fail.

## Self-check

- fix-code-correctness: no findings; noted the HEAD check is not red-checked, as named above.
- fix-consistency, LOW: the doc comment omitted the HEAD check — fixed.
- fix-consistency, LOW: the first trailer's 34 was the hunk's net, not the removal — fixed with a corrected trailer in a later commit.
- fix-proposal, LOW: the HEAD check cannot fail for the two fetch-only rows — disputed in part is not claimed; the check stays, since it costs one assertion and covers the `Pull` and `ReturnToPreviousTransition` rows. Fixed as proposed.
- fix-proposal, LOW: the seed-restore trailer's 7 is an estimate — left, named above.
- fix-proposal, LOW: not red-checked — named above.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- F1, for the reason in its disposition.

## Rulings

None.
