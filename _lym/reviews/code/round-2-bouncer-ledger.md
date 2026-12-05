---
round: 2
ledger:
  - key: move-reaped-with-starter
    rounds: [1]
    status: resolved
  - key: windows-isancestor-always-false
    rounds: [1]
    status: resolved
  - key: no-test-inpane-orch-survives
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: claude-accounts-doc-omits-handoff
    rounds: [1]
    status: resolved
  - key: startaccountmove-doc-lost-facts
    rounds: [1]
    status: resolved
---

Round 1's BLOCKING `move-reaped-with-starter` (F1) and MEDIUM `windows-isancestor-always-false` (F2) are resolved,
as are the two documentation keys F4 and F5.

`no-test-inpane-orch-survives` (round 1 F3, round 2 F1) narrowed from MEDIUM to LOW:
the hand-off and the guard are pinned now, and only the move verb's relaunching path lacks a test.
Its fix is a two-row table in `TestMoveAccountVerb`, which the finding text fully specifies.
