---
round: 2
ledger:
  - key: takeover-handover-discard-order-outside-core
    rounds: [1]
    status: resolved
  - key: run-fsm-background-names-moved-takeover-test
    rounds: [1]
    status: resolved
  - key: fabric-doc-names-deleted-recorded-merge-gone-reason
    rounds: [1]
    status: resolved
  - key: takeover-conflict-row-keeps-shed-status-bytes
    rounds: [1]
    status: resolved
  - key: deleted-parent-records-archive-row-not-held-by-successors
    rounds: [1]
    status: resolved
  - key: merge-in-unreachable-unmappable-arm
    rounds: [1]
    status: resolved
  - key: judge-takeover-unreachable-guard-arm
    rounds: [1]
    status: resolved
  - key: push-codec-refusal-wider-than-stated
    rounds: [1]
    status: resolved
  - key: merge-lock-test-comment-names-deleted-functions
    rounds: [1]
    status: resolved
  - key: crucible-test-comment-names-deleted-conclude-sides
    rounds: [1]
    status: resolved
  - key: shed-doc-codec-section-misses-takeover-decoder
    rounds: [1]
    status: resolved
  - key: takeover-parity-test-file-unnamed
    rounds: [1]
    status: resolved
  - key: incomplete-record-abort-recovery-loses-test
    rounds: [1]
    status: resolved
  - key: parse-error-text-changes-against-d5
    rounds: [1]
    status: resolved
  - key: shed-hub-test-without-hermetic-git
    rounds: [2]
    status: open
    class: scope
    severity: BLOCKING
    fix: mechanical
  - key: takeover-replay-drops-status-file-reread
    rounds: [2]
    status: open
    class: scope
    severity: BLOCKING
    fix: mechanical
  - key: own-merge-rule-holds-with-nothing-to-reset
    rounds: [2]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: handover-seam-test-never-reaches-parent
    rounds: [2]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
---

Round 1's keys are all resolved by the round 2 review.
Its two design-level keys were settled by entries added to the decision record:
the takeover, hand-over and discard verbs run as core rules, and the origin record readers return the tree path.

Round 2 raises four new BLOCKING keys, on the takeover and hand-over core rules and their tests.
Each finding states the behavior or test shape to restore.
The fix proposed for `handover-seam-test-never-reaches-parent` leaves one fixture fact unverified:
whether the prime code branch in `newPairFixture`'s hub has an upstream level with it.
