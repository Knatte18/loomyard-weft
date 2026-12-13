---
round: 1
ledger:
  - key: stall-cause-not-found-or-fixed
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: missing-holder-record-silent-noop-takeover
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: racing-newcomers-end-fresh-holder
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unendable-holder-spawns-without-backoff
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: landing-holder-exempt-from-liveness
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: no-test-takes-over-real-lock
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: stale-holder-record-pid-reuse
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: lymdirs-pusher-dir-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-pair-remote-omits-takeover
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key is new.

The central gap is that the change guards against a stalled pusher without explaining or fixing why it stalls.
The remaining MEDIUM findings concern the guard itself: it cannot act on a holder with no record, can end a holder that has just taken over, respawns without limit over a holder it cannot end, exempts a landing holder after a landed attempt, and has no test over a real held lock.
The LOW findings are pid reuse on a stale record and two documentation statements.
