---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `internal/testkit/tmuxrec/scenarios_test.go:157` now reads "no reading found the strand dead in both the listing and the status in paneEndPolls = %d reads; last = %+v", with the same arguments.
  Committed as `0f3b13706`.
  Only a failure message changed, so no assertion moved and no red-check applies.
  `lym loom fmt`, `lym loom lint-comments` and `go vet ./internal/testkit/tmuxrec` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
