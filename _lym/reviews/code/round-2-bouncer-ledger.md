---
round: 2
ledger:
  - key: fabric-test-code-grows
    rounds: [1]
    status: resolved
  - key: clone-late-hub-exists-refusal-lost
    rounds: [1]
    status: resolved
  - key: clone-shortname-validation-untested
    rounds: [1]
    status: resolved
  - key: add-rollback-existing-records-branch-untested
    rounds: [1]
    status: resolved
  - key: add-verdict-error-mappings-untested
    rounds: [1]
    status: resolved
  - key: add-rule-action-list-named-plan
    rounds: [1]
    status: resolved
  - key: moved-checkout-assertion-looser
    rounds: [1]
    status: resolved
  - key: hubwork-wayforward-unused-parameter
    rounds: [1]
    status: resolved
  - key: earlier-layout-lock-file-rule-outside-core
    rounds: [1]
    status: resolved
  - key: prerunseams-doc-names-removed-hook
    rounds: [1]
    status: resolved
  - key: required-seams-doc-omits-add
    rounds: [1]
    status: resolved
---

Round 2 marks every round 1 key resolved and files nothing new, so the loop converged.

The fabric test code shrank by a small margin; the review leaves its sufficiency to the run's parent.
The review also records unfiled coverage gaps from the test cuts, and an untested late hub refusal in `createHub`.
None of them is a ledger key, since none was filed as a finding.
