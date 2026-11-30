---
round: 1
ledger:
  - key: wiring-comment-omits-parentalign-eager-fabric
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: publish-row-comments-left-in-tests
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: summary-claims-only-newfinalize-opens-eagerly
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-llm-driver-claude-strand
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened four findings.
The wiring comment and the change description share one inaccuracy about which landing constructors open fabric at construction.
The other two are leftovers of the stale wording the task removes: `Publish` comments in tests, and a Claude-only phrase in `docs/overview.md`.
