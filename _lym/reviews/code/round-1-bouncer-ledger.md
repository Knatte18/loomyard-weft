---
round: 1
ledger:
  - key: archive-commit-fetch-unbounded-cmdline
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-door-and-blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: fabric-boundary-bullet-splits-compaction
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: one-push-per-remote-docs-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-omits-origin-expiry
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tag-delete-resolves-destination-per-tag
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: annotated-origin-tag-lease-refused
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: importance-doc-omits-expiry-attempt
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: summary-guard-bullet-removed-early-return
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, and all nine keys are open.

The one gating item is the unbounded by-SHA fetch in the origin archive-tag expiry.
The same verb's push already has a command-line cap; the fetch has none.

The other open items are the landing summary's description (merge danger and the guard bullet), stale or misplaced documentation, the per-tag destination resolution, and the lease on an annotated origin tag.
The annotated-tag item is marked `design-wrong` because the review offers two different behaviours and does not settle which one.

The review rejected one candidate, a push batch counting a ref with no status line as success, and raised nothing on scope.
