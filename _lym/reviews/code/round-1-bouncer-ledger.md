---
round: 1
ledger:
  - key: pattern-entries-cut-for-headroom
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: takeover-skips-autonomy-mailbox-without-old-record
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: operator-step-halt-loses-user-note-on-unread-status
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: lym-children-not-registered-in-runproc
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: missing-tier1-dobby-flow-test-operator-step
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: escalated-lines-resent-on-retried-takeover
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-orch-strand-stalls-whole-takeover
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: module-prunes-taken-over-forward-files
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: overview-answerer-paragraph-names-module
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: beam-help-names-module-mail
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-test-names-and-comments
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: relayengine-log-prefix-missing-space
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so the ledger starts with the review's 12 findings (F1 to F12), in order.

- F1 is a BLOCKING decision. Commit 8e72ea30e cut clauses from four undeclared PATTERN entries to meet the headroom line. The parent chooses whether to accept or restore the cuts.
- F2 and F3 are gating design bugs in internal/relayengine, in the takeover and in the held operator-step note. Their fixes are specified locally.
- F4 is a decision on runproc registration, for the parent.
- F5 is a missing tier1 flow test.
- F6 to F8 are LOW design findings in the takeover.
- F9 to F12 are wording and consistency fixes.
