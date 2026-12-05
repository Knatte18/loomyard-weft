---
round: 1
ledger:
  - key: extra-round-grant-before-continue-checks
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: rulings-not-limited-to-closed-scope
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: operator-decide-step-contradicts-arbiter-stencil
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: ruling-notes-share-parent-decision-title
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: settle-event-draft-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: ruling-note-slugs-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: extra-round-reading-ignores-recorded-continue
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: carried-grant-matches-later-generation-round
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: failed-grant-write-leaves-partial-file
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: orch-role-stale-on-rulings-and-extra-round
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: awaits-operator-open-extra-round-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: driver-note-loop-single-note-tested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: duplicate-in-scope-grant-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first review; the ledger has no earlier entries.
The keys map to F1 through F14 in review order.
Gating at MEDIUM: `extra-round-grant-before-continue-checks` (F1), `settle-event-draft-untested` (F5), `ruling-note-slugs-untested` (F6).
