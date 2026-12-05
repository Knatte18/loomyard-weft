---
round: 1
ledger:
  - key: triage-create-depends-on-passes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: retro-board-skips-triage-guard
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: run-settings-caller-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-lym-files-omits-triage-record
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, none recurring.
F1 is the one gating finding: a note's own `depends_on` carries onto the created triage task unjudged.
F2 is the retro verb's board opener, which wires no triage listing.
F3 and F4 are a stale doc comment and a missing PATTERN list entry.
Each fix is a local correction its finding text already fixes.
