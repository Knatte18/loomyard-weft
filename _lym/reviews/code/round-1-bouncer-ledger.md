---
round: 1
ledger:
  - key: skipped-or-confined-assignment-sets-variable
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unquoted-expansion-not-field-split
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: unexpanded-dollar-path-matches-repository
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: forget-rule-misses-indirect-assignments
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: docs-omit-bare-mention-forgets-variable
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: error-misnames-climbing-and-quoted-dirs
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 (first round). Six findings: three MEDIUM design, two LOW design, one LOW consistency.

The reviewer reports that the diff does what the board entry asks, and that both reported commands pass.
The open findings share one theme: the audit now resolves shell variables, so its model of a variable can differ from the shell's, which can let a git write outside every created repository pass.

- The three MEDIUM keys cover which assignments take effect, how an unquoted value is split, and whether a path still holding a `$` may match a created repository.
- The LOW keys cover assignment forms the forget step misses, the undocumented rule that a bare mention forgets a variable, and misleading error wording.
