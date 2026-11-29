---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The proposed `done`-only guard also hides lists that were computed for stuck and dead batches, so the guard excludes only `failed` batches, whose digest records no lists."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F2, fixed differently.**
  `RenderProgress` skips the indented lines when the batch is `failed`.
  The proposed `bs.Status == DigestStatusDone` guard was not made:
  `internal/websterengine/recordbatch.go:633` records a stuck batch's lists like a done one's,
  and `PersistRecoveryTerminal` (`internal/websterengine/recoverbatch.go:824`) sets deviations and departures on stuck and dead recoveries too.
  The merge base showed those batches' departures, so the proposed guard would have dropped them.
  The doc comment, the stencil's progress paragraph and summary sentence, the change description and the `TestRenderBatchLists` row follow.
  The row gained a `failed` batch expected as a bare line and a `stuck` batch expected with its lists.
- **F3, fixed.**
  `progressDigestLines` collapses a rename's `old`, `new` and `reason` onto one line, and the row gained a reason holding line breaks.
- **F4, fixed.**
  The stencil's "only implementer output" sentence names the indented Progress lines too.

The first commit applied F2 as proposed together with F3 and F4; the second commit narrows F2's guard.
`lym gate test ./internal/websterengine ./contracts/stencils` passed after the last change, and `lym loom validate-description` reports no finding.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, stale `## Tests` section of the change description: fixed as proposed.
- fix-consistency, LOW, stencil sentence "a batch an earlier session recorded needs no digest of yours" broader than the lines rendered:
  fixed differently, as "a batch whose line has them", because the guard changed.
- fix-proposal, MEDIUM, `done`-only guard hides computed lists of stuck and dead batches: fixed as proposed.
  The stencil's summary sentence now also takes an earlier session's lists from its Progress lines whatever the batch's status.
- fix-affected-set, LOW, stale `## Tests` section: merged with the fix-consistency finding above, fixed as proposed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
