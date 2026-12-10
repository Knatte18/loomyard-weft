---
round: 1
ledger:
  - key: release-goahead-rules-cut
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: mechanical
  - key: open-fork-rule-unreachable-after-cycle
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: summary-cut-table-incomplete
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: orch-rules-placement-unreachable
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: landing-count-overlaps-notices
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so there is no earlier ledger to carry forward.

- release-goahead-rules-cut (F1): the trim cut three release and go-ahead rules from `contracts/orchrole/orch-role.md`: draft until release, queue order, and parked only on the operator's word. The board entry forbids cutting those rules even where a board skill also states them. The change description's claim that no such rule was cut is then false. The fix restores the lines word for word, so it is mechanical.
- open-fork-rule-unreachable-after-cycle (F2): the open-fork rule for a context cycle moved to `role-stop-forks.md`. Nothing a resumed session does leads it to that file. The review offers two fixes, widening the list line or moving the sentence back, which is a choice about where the rule lives, so it is design-wrong.
- summary-cut-table-incomplete (F3): the Rules cut table in `_lym/landing/summary.md` leaves out the land_notice clause and gives the wrong reason for cutting the recipe list.
- orch-rules-placement-unreachable (F4): the rule that sends orch-only durable rules to the orch rules is now only in `role-findings.md`, which the orch reads only after it has already made that choice. The review offers two fixes, so it is design-wrong.
- landing-count-overlaps-notices (F5): the research report's count of 238 "landing lines" also counts other notices. The fix relabels the row in the report.
