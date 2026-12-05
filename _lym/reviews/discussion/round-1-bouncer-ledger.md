---
round: 1
ledger:
  - key: one-write-create-release-cannot-release
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: outsider-text-via-removed-note
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: create-allow-list-refuses-ordinary-bundles
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: settle-batching-reads-nonexistent-run-level
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: cleared-skip-held-after-escalate
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: depends-on-and-release-owner-is-parent-call
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: orch-sweep-ignores-triage-skip
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: orch-sweep-second-taker-of-due-notes
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: haiku-100k-cap-unpinned
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised nine findings: two BLOCKING and three MEDIUM design findings, one MEDIUM decision for the parent, and three LOW.
The release path in D4 and D5 is the root problem: F1 and F6 both turn on who releases a task, and F6's choice (2) is F1's path (c).
F2 and F3 are both about D5's create-write guard, one too loose and one too tight.
F4 and F5 are dobby settle and escalate mechanics in D6.
