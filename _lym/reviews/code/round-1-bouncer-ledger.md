---
round: 1
ledger:
    - key: role-intake-trusted-logins-rule-names-no-autonomy-row
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: test-cost-claim-without-package-costs-counts
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
---
Round 1 raised two findings.
F1: the new intake role rule leaves setting `board.intake_trusted_logins` to the operator without naming the `vet-issue` row or pointing at `lym beam autonomy` (`contracts/orchrole/role-intake.md`).
F2: the change description and commit 2d12d7bd4 claim the test reseeding makes `internal/boardcli` cheaper but give no `package_costs` counts.
The review found the write guard, the trusted-list source and the verdict coverage sound, and rejected the ask to route the guard through `stopclass.Decide`, the ask to edit the board skill and the ask to revert 2d12d7bd4.
