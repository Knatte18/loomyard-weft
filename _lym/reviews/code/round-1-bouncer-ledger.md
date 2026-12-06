---
round: 1
ledger:
  - key: forward-missing-run-tag
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: dobby-line-loses-topic
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failed-first-run-listing-settles-forwards
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failing-message-blocks-mailbox
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: run-notice-rules-name-stripped-level
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: kind-rules-contradict-operator-held-frames
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: dropped-beam-no-relay-check
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: carried-fallback-markedat-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: creel-post-help-lines-deleted
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: runs-relisted-per-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: markheld-journal-record-per-tick
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: duplicate-settle-assertions-protocol-test
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: orchroute-doc-stale-tally
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised thirteen findings: eight MEDIUM, four LOW and one NIT, with no BLOCKING one.
Six are gating `design` findings at MEDIUM: the missing run tag on forwards (F1), the lost topic on dobby lines (F2),
the failed first run listing (F3), the mailbox blocked by one failing message (F4),
the dropped beam relay check (F7) and the untested carried journal fields (F8).
The rest are `consistency`, `scope` or LOW and are fixed alongside.
