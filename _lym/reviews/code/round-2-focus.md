---
round: 2
focus:
  - "In internal/loomcli/circling.go circlingVerb, the parent's decision is recorded before the arbiter attempt is marked overridden: settle whether an arbiter conclusion landing between the two, which can run withdrawClosedDecision in internal/shedarbiter/budget.go at a budget-closed escalation, is detected, and whether the verb's output and its failure-path refusal then state truthfully whether the recorded decision still stands."
  - "In the endArbiterAttempt closure in internal/loomcli/circling.go preRun, and in settleExisting in internal/shedarbiter/call.go: settle whether an arbiter strand recorded after the verb first read the in-flight marker is still stopped, and whether a restarted driver reads the overridden mark before attaching to a live strand of an overridden attempt."
  - "In internal/shedarbiter/call_test.go, settle whether a test sets up a budget-closed escalation with a pending circling decision, marks the attempt overridden, ends the wait by timeout or death, and asserts cause overridden with the decision not withdrawn, failing if the overridden guard in handOnWith is removed."
  - "In contracts/orchrole/role-run-calls.md and contracts/orchrole/role-chases.md, settle whether the orch's text still says the circling verbs refuse it while an arbiter holds a stop, and whether it tells the orch that a hand-on with cause overridden after its own circling call is no fault and is settled by lym loom resume."
---

The gating entries cover the two ordering windows around the override and the missing withdrawal test.
The last entry covers the orch text, without which the parent never makes the override.
