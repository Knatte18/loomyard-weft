```yaml
lens: fix-proposal
outcome: reported
```

Task: check the fixer's as-proposed fixes (F3 to F8) for a case where the proposed change is wrong or breaks something elsewhere.

No findings.

- **F3:** the restored `remove` runs on the step's own copy after `unwire --apply`. The tier1 gate passed with it. The red-check showed the step fails at `hubmutation_integration_test.go:142` when `remove` is broken. Nothing else shares that copy, so it breaks no later step.
- **F4:** the study outcome and index entry now name both packages as not restructured on the code side, and they say the dobby readings test was not measured. No other text claims the fabriccli code side was done.
- **F5, F6, F8:** these are comment-only edits, and the gate passed. Each new sentence matches the code it describes:
  - The anchor pair-move steps use `newAnchorPairHub`. The second-clone step uses `newAnchorCLIHub`.
  - The remove scenario shares `owedHub` between the settling step and the owed-landing step.
  - Only the target-pair step in the merge scenario and the push-and-unwire step in the hub-mutation scenario copy their own hub.
- **F7:** the unsourced cost figures are dropped and the three-copy rule is stated without them. Nothing else in the description relies on those numbers.

Minor, below `LOW`: the description's "stays" table counts come from the base-tree census. The `613` and `688` code-process figures come from the study, which ran at `e5fc0e183`. The description words them as "such as", so nothing is falsified.

Tool calls made: none; the context already held everything this lens needed. No throwaway repositories were created.
