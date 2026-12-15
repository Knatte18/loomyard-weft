---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The proposed wording "use that number in the commands above" read as an instruction to use the new number at once, which the fix-proposal fork showed cannot be followed in order, since the branch restore needs the old number 6. The comment now says to write the new number into the commands for the next restore.
---

## Changes

- F1, `internal/prreview/review_realgithub_test.go:32-33`: the fallback now reads "open a new one from the branch into main. Then set realNumber to its number, and write that number into the commands above for the next restore."
  Two commits: the first carried the proposed wording; the second narrowed it after the fix-proposal fork's finding.
- Gate: `lym gate test --guards ./internal/prreview` passed after the first commit's wording; the second edit changed comment text only, checked with `go vet ./internal/prreview` and `lym loom lint-comments`.
- No test added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW, the instruction to use the new number in the commands above cannot be followed in order — fixed-differently, by the second commit's wording.

## Disputed

None.

## Deferred

None.

## Rulings

None.
