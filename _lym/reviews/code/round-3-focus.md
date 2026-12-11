---
round: 3
focus:
  - "internal/landingshed/finalize_narrowing.go#narrowedGate and internal/landingshed/verifygate.go: settle whether Finalize's landing gate runs tiers 1 and 2 over the whole tree in every case, with only tier0 narrowed from the task's merge base. Check that no path still wraps the finalize call in gateslot.DiffCall, for example through an overDiff field, a mergedUpToDate case or a verified-tree record."
  - "Dead and stale code after any such change: settle whether verifytree.PassesOnTree, gateslot.DiffCall and landingshed's passedByAnotherCall and treePasses are removed or still have a production caller, and whether the tests in internal/landingshed/verifygate_integration_test.go and internal/verifytree/verify_integration_test.go still fail when narrowedGate is broken."
  - "Docs and summary against the code: settle whether internal/landingshed/doc.go, pattern/PATTERN-gate-slot.md, internal/gateslot/template.yaml, internal/gatecli/doc.go and _lym/landing/summary.md describe the landing gate as the code behaves, including any claim about gateslot.AdoptGateKey and any claim that tiers 1 and 2 run whole at every landing."
---
Round 3 checks the fix for the one open BLOCKING finding.
