---
round: 2
focus:
  - "Tests of the run relay's decide flow (internal/relayengine/answerer_test.go, and internal/beamcli or internal/loomcli where such a test lives in the diff da9a118ef42f6631bc4b2cec62566790d34284e7..HEAD): does any test hand-write the output envelope or refusal of `lym loom decision add`, against PATTERN-test-stand-ins, and do the tests still pin the recorded call, the refusal hand-on and the no-second-record retry they claim to?"
  - "internal/loomcli/decisionlabels.go#answererCallerRefusal: for each refusal it can return, including when the run's beam chain does not read, is the way forward the message names a call the same code accepts, and does a test assert it?"
  - "internal/relayengine/decision.go (recordDecision, addDecision) with internal/beamcli/lymchild.go#runLymVerbAs: when the child ends with no envelope after it may have committed, what does the orch get told, and does it match what the record can hold?"
---
