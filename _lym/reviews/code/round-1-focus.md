---
round: 1
focus:
  - "internal/landingshed (finalize.go, finalize_narrowing.go, verifygate.go): does Finalize run tiers 1 and 2 over the whole tree again, while tier 0 keeps the narrowing it had before 5199821a0? Check that no narrowed path remains reachable at tiers 1 and 2."
  - "internal/gatecli, internal/gatecore, internal/gateslot, internal/verifytree: is each part of the 5199821a0 narrowing reverted, with no leftover half-revert such as an unused scope helper, a stale flag, a budget or tier record that still assumes narrowing, or a template.yaml entry left behind?"
  - "Work done on top of 5199821a0 since it landed: in files the revert touched, did any later work get dropped or overwritten? Read any merge through git show --remerge-diff and settle each conflict in favour of the later work, as the record says."
  - "Board-tidy upkeep: was the whole-tree stand-in added by 5199821a0 removed, and is the upkeep step kept only where it does not stand in for the landing gate?"
  - "pattern/PATTERN-gate-slot.md and pattern/PATTERN-test-speed.md, plus the doc.go files: do they describe the whole-tree Finalize again and agree with the code? Check for leftover narrowing wording."
  - "Tests changed in the revert (verifygate_integration_test.go, scopes_integration_test.go, verify_integration_test.go, scope_test.go, budget_test.go, cli_test.go): do they still check what they say, and were any assertions loosened or deleted to make the revert pass?"
  - "Commit messages: do they name the revert and the departures from a pure revert?"
---

Seed focus for round 1. The answer key is the operator decision in the record: revert the narrowing of 5199821a0 at Finalize tiers 1 and 2, keep tier 0's earlier narrowing, keep later work, and drop the stand-in.
