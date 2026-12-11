---
round: 2
focus:
  - "In internal/weaverengine/strand.go (driftGateHandedToParent, and classifyAttempt's NEEDS_PARENT case) and markNeedsParentStop in internal/weaverengine/run.go: does the terminal hand-off, and the mark that makes the re-step wait for a drift amendment, happen only when the report says the drift is intended, as the decision record asks? Settle what happens to a NEEDS_PARENT report asking for another step while the drift gate entry fails."
  - "In contracts/stencils/weaver/weaver-template-batch.md (the drift paragraph and the report section) and the gate re-prompt a worker receives (internal/shuttleengine/gate.go, and batchGateSpec in internal/weaverengine/strand.go): can a worker that already wrote an OK report and then gets a drift finding follow all of these instructions at once and reach the parent hand-off?"
  - "In reenter (internal/weaverengine/resume.go) and markNeedsParentStop (internal/weaverengine/run.go): does the drift-amendment refusal hold when reading the amendments failed at the stop, and what on disk (the plan baseline written by runplan.RestampBaseline, state.json) has changed when the re-step is refused?"
  - "In batchGateSpec (internal/weaverengine/strand.go): what does the wrapped drift entry do when the weaver row sets pass_on_cap on it, given that evaluateGate in internal/shuttleengine/wait.go rejects a terminal result from a pass_on_cap entry?"
---

The entries follow the #441 drift hand-off, where round 1's open behaviour questions sit.
