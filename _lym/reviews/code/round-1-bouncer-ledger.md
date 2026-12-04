---
round: 1
ledger:
    - key: record-step-refused-no-type-label
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: trust-helper-duplicated-and-restates-production
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: no-bolt-replayer-registration-before-board-write
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 maps F1, F2 and F3 to the keys above.
F1: the real-GitHub intake test's record step gives no labels, so the board refuses issue #5 and the filter assertion never runs.
F2: `authoredByOther` copies a helper of `internal/hubissues` and restates production's trust formula; the fix pins the author as a literal.
F3: the test writes the board without `boardkit.InstallReplay`.
