---
round: 2
ledger:
  - key: hardcap-operator-alone-misses-unread-level
    rounds: [1]
    status: resolved
  - key: override-check-runs-on-write-only
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: beam-without-board-entry-skips-own-overrides
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: resolvecells-override-before-unread
    rounds: [1]
    status: resolved
  - key: autonomy-page-silent-on-unread-root
    rounds: [1]
    status: resolved
  - key: stale-unread-column-wording
    rounds: [1]
    status: resolved
  - key: slackcli-doc-stale-relay-bound
    rounds: [1]
    status: resolved
---

Round 1 raised seven findings. Round 2 resolved five of them: the hard-cap operator-alone wording, the override ordering in ResolveCells, the autonomy page's unread-root notice, the stale unread-column wording and the slackcli doc. Two decision-class findings are carried and still open for the parent's ruling. They are the config check that runs on a write alone (MEDIUM) and the beam read under its own name without a board entry (LOW). Neither is gating. Round 2 has no BLOCKING finding and no design finding.
