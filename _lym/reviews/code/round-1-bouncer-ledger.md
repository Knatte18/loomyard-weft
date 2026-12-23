---
round: 1
ledger:
  - key: helplint-text-dropped-silently
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: helplint-reassigned-parameter-marked-whole
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: partly-read-texts-not-told-to-writer
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: helplint-names-matched-without-block-scope
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: broken-gomod-read-as-no-module
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-danger-blast-radius-omits-gate
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: helplint-star-width-marked-whole
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: gateslot-doc-omits-testcountrisetext
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: shared-helpers-log-gate-test-prefix
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (F1 to F9, in ledger order F1, F2, F3, F4, F5, F6, F7, F8, F9).

The review finds that the diff does what the board entry asks, and that the test count side shares its code with the gate.
The findings above LOW all concern a help text that the source reading in `internal/helplint` misses or reads only in part.
Two of them are gating: a text dropped without a word, and a reassigned parameter counted as known whole.
The third is that the writer's instructions do not mention `partly_read`, while some texts near the cap are only partly read.
The review rejected one point, on a package variable reassigned in a function, because no such reassignment was shown in the tree.
