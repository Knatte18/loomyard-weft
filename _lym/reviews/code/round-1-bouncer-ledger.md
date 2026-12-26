---
round: 1
ledger:
  - key: copypeerkey-lock-order-deadlock
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: mark-and-key-settled-in-two-steps
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: failed-removal-discards-new-mark
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: blocked-machine-key-rule-text
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-names-incomplete-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docs-omit-pre-change-key-files
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: peerpendingname-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: seven findings, all new.

- The one gating item is the lock order between `copyPeerKey` and `DiscoveryKey` (from code reading, not reproduced).
- Two LOW design items concern the marks of unlearned keys: the mark and the key are settled in separate steps, and a failed removal drops the new key's mark.
- Four LOW items are text or documentation: the rule on blocked machines, the test named in the pattern file, the key files left from before the change, and a stale comment.

The review rejected a claim of unrequested scope for the test commit in `internal/farmlive`, and a claim that `markProved` adds a second deadlock path.
