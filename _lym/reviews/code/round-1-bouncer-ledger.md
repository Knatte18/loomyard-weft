---
round: 1
ledger:
  - key: notice-live-arbiter-tackler-hold-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: innerrun-stale-doneseen-removal-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: dobby-cut-missing-loosened-check-trailers
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: card17-covered-battencli-tests-kept
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: rig-fields-without-writer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: unused-params-and-result-on-new-rules
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 found no change in production behaviour. Its findings are two rules the cut leaves untested (the notice hold for a live arbiter or tackler, and removal of a stale done-seen marker), missing `Loosened-Check:` trailers on the dobby-cut commit b3474595e, battencli tests that card 17 named as covered but that remain, and leftover rig fields and unused surface on new rules.

The review checked the large test hunks by sample only, so further untested rules may remain.
