---
round: 1
ledger:
  - key: takeover-handover-discard-order-outside-core
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: run-fsm-background-names-moved-takeover-test
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: fabric-doc-names-deleted-recorded-merge-gone-reason
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: takeover-conflict-row-keeps-shed-status-bytes
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: deleted-parent-records-archive-row-not-held-by-successors
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: merge-in-unreachable-unmappable-arm
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: judge-takeover-unreachable-guard-arm
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: push-codec-refusal-wider-than-stated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: merge-lock-test-comment-names-deleted-functions
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: crucible-test-comment-names-deleted-conclude-sides
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: shed-doc-codec-section-misses-takeover-decoder
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: takeover-parity-test-file-unnamed
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: incomplete-record-abort-recovery-loses-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: parse-error-text-changes-against-d5
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

First round, so there is no prior ledger to carry forward, and every finding of the review is open.

Two keys turn on the design.
`takeover-handover-discard-order-outside-core` needs either the three flows run as core rules or a parent-recorded departure from D3.
`parse-error-text-changes-against-d5` needs the parent's word on either way out.

`takeover-parity-test-file-unnamed` was filed LOW and is held at BLOCKING because it cites `PATTERN-test-speed`.

The other keys are local corrections to card text, targets or planned test rows.
