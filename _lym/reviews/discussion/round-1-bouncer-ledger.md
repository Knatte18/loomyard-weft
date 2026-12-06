---
round: 1
ledger:
  - key: reroute-loses-reply-hold-chase-knockoff
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: reroute-bound-stuck-module
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: answerer-relay-carries-lym-authority
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: pattern-autonomy-module-false-and-untested
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: reroute-slug-source-and-bare-notices
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: hold-notice-not-signed-as-module
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: relay-gone-or-moved-asker
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: forward-drops-topic-run-tags
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: quoted-original-carries-level-stamp
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: orch-seam-err-no-orch-strand-contract
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d8-flipped-rows-text-and-sweep-row
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: pattern-autonomy-table-renders-claim
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: autonomy-route-unread-column-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d8-cycle-check-transitive
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: d6-landed-source
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: open-risk-repeats-settled-assumption
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stopclass-acceptance-no-tier
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

First round, no earlier ledger.
Each key maps to one finding of the round-1 review, in order F1 to F17 minus none: F1 to F17 map to the keys above in the order listed.
The four BLOCKING keys gate the loop.
The design-class MEDIUM keys also gate it.
The BLOCKING reroute keys (reply hold, stuck module, answerer authority) change D3, D4 and D11, so their fixes need a fresh review.
