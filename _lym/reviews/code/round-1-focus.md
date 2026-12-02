---
round: 1
focus:
  - "internal/fabricengine/broad*_test.go: does each D7 list item (reconcile local and origin, clone fresh and adopting, pull fast-forward and rewrite, push success and each rejection class, scoped commit, merge landing and handover, takeover) have a test that drives only the exported API and asserts real outcomes, or is a flow shape missing or reduced to a smoke check?"
  - "internal/fabricengine/broadguards_test.go: does the destruction gate table cover all four checks through the exported verbs that destroy, with a case that fails when each check is removed, and does the required-seam refusal case match D7?"
  - "internal/fabricengine/broadrig_test.go: with FABRICENGINE_TRACE2_ROOT set, does each verb call get its own trace2 directory, set for that call alone and off otherwise, with LYM_FIXTURE_GIT recorded so fixture git can be left out; is the switch documented in the rig as D7 asks?"
  - "internal/fabricengine/builderbudget_test.go and export_test.go: is builderCallCap equal to the measured total and within the at most 400 target, are only TestEngineTests_StayWithinTheBuilderCallCap and TestBuilderCalls kept besides the broad tests, and does the engine have at most 60 top-level tests?"
  - "The deleted engine tests: did the cut drop coverage of data-destroying or record-corrupting behavior that no broad test now catches, and does any parser moved under D4 into internal/gitrepo lose its only test?"
  - "Loosened checks: do the changes to broadflows_test.go, broadlocks_test.go and cmd/lym/cwdmutation_test.go widen or remove an assertion, and does any commit in the range carry a Loosened-Check trailer naming a measured cause?"
  - "Scope: do docs/overview.md, internal/fabricengine/doc.go and tools/sandbox/SANDBOX-FABRIC-SUITE.md changes follow from the cut, avoid naming the tooling that wrote the change, and keep doc.go documenting only its own package?"
  - "Test hygiene in the broad tests: tier gating with tiergate.Require, t.Parallel use against the core.hooksPath global-config test, timing-free lock interleavings, and tautological assertions that compute the expected value by calling the code under test."
---

Round 1 seed from the decision record (D1, D7) and the diff against 762fdbfba.
The diff mostly deletes the narrow engine tests and adds the remaining broad flow tests, the guard table and the trace2 rig.
