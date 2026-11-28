---
round: 1
entries:
  - key: preflight-key-names-from-literals
    status: closed
    finding: F1
    reason: "73532b0ef adds batcher.ChoiceKeyNames() in keynames.go, built from the module constants; activeInstead and preflightshed's batchifierWayForward both use it, leaving no literal module name in preflightshed's non-test code."
  - key: wire-time-profile-refusal-no-way-forward
    status: closed
    finding: F2
    reason: "4ea0c19d6 and a388138b2 give both batcher.Named error branches in loomcli/wiring.go a way forward (retired key: 'then re-run the verb'; else batcher.yaml or webster.batch_profile), pinned by TestWire_BatchProfileFaults."
---
