---
round: 1
ledger:
  - key: orch-role-user-note-pointer-unnamed
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: board-skill-restates-intake-off-board-rule
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: autonomy-table-no-restate-misses-new-specs
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: spec-name-constant-comments-lean-on-symbol
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised five findings against the split of the board policy into topic specs.
The review found no defect in the new code branches.

The one gating item is the orch role's pointer to the `user` note rule, which names neither `lym board policy notes` nor its spec (review F2, relabelled from LOW consistency because it breaks `PATTERN-one-job-text`).
The rest are a repeated rule clause in the board skill (F1), a rule document whose no-restating list omits the new specs (F3), an understated blast radius in the change description (F4) and the comment form of five spec-name constants (F5).
All five have local fixes that the finding text states.
