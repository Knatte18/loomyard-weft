---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed `fabric` leaves out landing, which a mistake in the restored decisions in internal/landingshed breaks. The line reads `hub`, one word covering landing, the fabric verbs and pushes."
---

## Changes

Both changes are in `_lym/landing/summary.md`, and `lym loom validate-description` passes on the result.

- **F2:** added `## To check by hand` before `## Merge danger`, naming the unrun file-length test, the cap of 1546 and the call that runs it.
  The optional sentence that the test passed during review is left out, since the description never tells the way there.
  That the last full check did not run the test rests on the review; I did not read that check's report.
- **F3:** the `**Blast radius:**` line reads `hub` instead of `landing`.
  The `**Door:**` line is unchanged.

No source file or test changed, so there is nothing to commit in the repository, and I ran no test gate and no red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
  It did not confirm that the file-length test is the only test the last full check skipped.
- fix-proposal, LOW, the sentence that the test passed during review: fixed as proposed, the sentence is removed.
- fix-proposal, LOW, blast radius `fabric` leaves out landing: fixed as proposed, the line reads `hub`.

## Disputed

## Deferred

## Handed to the parent

## Rulings
