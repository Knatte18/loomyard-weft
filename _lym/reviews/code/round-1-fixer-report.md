---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed list of packages and callers breaks the rule that the blast radius is one word (contracts/specs/loom-final-summary-spec.md, internal/summaryparser/description.go mergeDangerFindings). The line reads `pushes`, which covers the board writes and the hand-over pushes."
---

## What changed

- **F1** (commit 59c983a7d): the `HandOverOwnedElsewhere` doc in `internal/pairteardown/handover.go` now says `BackoffSleep` serves the pushes of the owed commits, and `Notifier` their failed-push notices and the hand-over notice.
- **Comment-wrap repair** (the commit after bcce71f8c): the F1 sentences in the same doc comment now stand one per line.
- **F2, F3** (commit bcce71f8c, one group, since both change `handover_integration_test.go`):
  - The declined-push hand-over row passes a recording notifier and a counting sleep, and asserts one notice naming the prime records branch and at least one sleep.
    The review left the failure class unverified: the notice is posted, so the class is not a deferred one.
  - `TestSetOwners`' refusal rows and `TestBoard_SetStatusPushed`'s table rows record the backoff delays and assert them: 1 s, 2 s and 4 s on the unreachable-push rows, none elsewhere.
  - The prime-push takeover row asserts one hand-over notice naming the taken-over run.
- **F4, fixed differently** (`_lym/landing/summary.md`, not committed by this round): the blast radius reads `pushes`; the proposed list of packages and callers was not used, for the reason above.
- **Self-check follow-up** (same file): the `## Changes` bullet on the tests' sleeps now says that rows record the calls they assert.

Verification: `lym gate test --tier 1 ./internal/pairteardown ./internal/boardengine` reported 0 failed, and its log shows the changed rows passing.
`lym loom validate-description` accepts the summary.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (stale "no-op backoff sleep" bullet in the summary): fixed with my own wording.
- fix-proposal, BLOCKING (F4's multi-word blast radius fails the description check): fixed, with the one word `pushes`.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
