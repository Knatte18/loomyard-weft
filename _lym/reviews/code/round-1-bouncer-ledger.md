---
round: 1
ledger:
  - key: merge-danger-door-and-blast-radius
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: dobbyengine-fabric-import-allowlist
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: countlandings-drops-unread-driven-landings
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: pusher-exit-timing-two-sighting-docs
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: dobbyengine-doc-describe-seams
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pushsummary-doc-board-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: old-build-board-pushers-manual-end
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 is the first round; there is no prior ledger.

The review raised seven findings, none gating.
Two MEDIUM consistency findings: the change description's Merge danger section calls an outward-pushing change two-way with too narrow a blast radius (mechanical wording fix), and dobbyengine takes fabric imports for the board-sync string, widening its seam-test allowlist without a trailer and contradicting its package doc (fix moves the string behind a `PushSummaryDeps` seam, a contract change).
One LOW design finding: `countLandings` marks landings counted even when the driven-beam list fails to read, so those landings are never described (fix changes control flow and adds a test).
Three LOW consistency doc findings: pusher exit timing ignores the two-sighting rule, the package doc names only the own beam's describe seams, and the push summary doc omits the board's way forward.
One LOW decision for the parent: whether the one-time manual end of old-build board pushers is acceptable.

Verdict: CONVERGED.
