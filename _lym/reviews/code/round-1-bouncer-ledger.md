---
round: 1
ledger:
    - key: state-dir-walk-finds-account-dir
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: partial-stat-failure-counts-batch
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: summary-cost-claim-and-hand-check
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: checkstart-doc-omits-report-clause
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1: F1 (BLOCKING design) says a tented start under the shipped policy is still refused, because the walk beneath the guarded state directory finds the account directory that the policy grants for writing. Its fix changes the probe's contract, so it needs a fresh review. F2 is a LOW stat-batch false refusal. F3 is a stale change-description claim. F4 is a NIT about a checkStart doc line. All three have local fixes.
