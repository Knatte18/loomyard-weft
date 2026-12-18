---
round: 1
ledger:
    - key: foreign-ref-separator-literal
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: filing-check-rereads-pruned-foreign-entry
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: recheckboard-reports-foreign-slug-landed
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: spec-omits-foreign-refusals
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: unlisted-hub-reported-as-unreadable-board
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round. The change lets a proposal part's `depends_on` name another hub's board entry as `<hub shortname>:<slug>`.

Five findings are open. Two gate: the repeated separator literal in the depends-unknown message, and the filing-time check that re-reads the other hub's board and can halt Raddle-File over a wait already met. The second changes what filing checks and the signature of `CheckForeignDependency`, so its fix needs a fresh review. The three LOW findings concern `RecheckBoard`, the spec line and the unlisted-hub error wording.
