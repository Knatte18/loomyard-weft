---
round: 1
ledger:
  - key: pause-cleared-before-halt-recorded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: status-spec-pause-after-misdescribed
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: status-field-ownership-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-omits-unrun-filelength-test
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: empty-holder-slug-in-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-overstates-match-with-fired-condition
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (first round, no prior ledger). Six findings are open.

- F1, `pause-cleared-before-halt-recorded`: the gating finding. `ConsumePause` clears `pause_after` before the halting Stuck is persisted as blocked. The proposed fix moves the clear into the blocked persist, which is a design change and needs fresh review.
- F2 and F3 are doc and comment drift in the status spec and the Status ownership comment. If F1's fix moves the clear, both change wording.
- F4 and F6 concern `_lym/landing/summary.md`: the unrun test account, and the overstated match with a fired condition.
- F5 is an empty holder slug in the queue-wait wording.
