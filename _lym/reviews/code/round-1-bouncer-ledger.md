---
round: 1
ledger:
    - key: vet-issue-no-settlement-row
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: orch-not-sent-to-role-intake-for-waiting-issue
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: vetting-covers-unread-comments
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: conclusion-line-names-recorded-issue-waiting
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: failed-agent-start-hides-waiting-issues
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: marked-entries-stay-skipped
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: waiting-line-without-agent-records-no-event
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overview-ties-line-to-agent-end
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: failed-line-two-meanings-doc-go
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so there was no earlier ledger to carry forward.
Nine findings are open. The main path works. F1 is BLOCKING because the operator-only vetting step has no row in the autonomy table. F2 is its companion, because the orch is not pointed at `role-intake.md` when a line names a waiting issue.
F3 and F6 are decisions for the run's parent. F4, F5 and F7 are small dobby fixes. F8 and F9 are wording fixes.
