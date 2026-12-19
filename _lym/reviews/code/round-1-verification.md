---
round: 1
entries:
  - key: decision-add-envelope-stand-in
    status: closed
    finding: F1
    reason: "81c2b0d94 removes decisionAdds and both uses from answerer_test.go; answererdecide_test.go pins the decide flow through a recording wrapper over the built lym on a real hub pair, the refusal being the verb's own (wording updated in c5865c012). Note: tier1 tests of relayengine pass 37/37, but the gate exits 1 on the package's cost baseline (processes and git calls), which needs a stated baseline raise or a cheaper test."
---
