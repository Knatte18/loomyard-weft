---
round: 2
focus:
  - "internal/gatecli/farmroute_test.go TestFarmBar and internal/gatecli/farm_test.go: does a test still call farmBar and listenerDrainCause with call-derived facts and assert each cause text, so a miswired RunFacts or DrainFacts field would fail one?"
  - "internal/gatecli/farm_integration_linux_test.go and run.go: is each listen refusal (outside a hub, farm off, no listen address, corrupt token) and the no-listener-with-farm-off-or-unpaired check reached by a test that runs runFarmListen or the gate call, not only by farmcore's rule rows?"
  - "internal/gatecli/farmrun_integration_linux_test.go TestFarmFlowsOnOneLiveFarm: does any flow write the hub's default-layer gate config while the shared listener serves, or leave a changed setting such as gate.slots for the flows after it?"
  - "internal/gatecli scopes_integration_test.go, test_integration_test.go, detachfront_integration_test.go: do the decisions these files drive through live hubs sit in I/O-free code with tier0 rows, and does the change description state the tier1 and tier2 times reached against the Goal's targets?"
  - "docs/research/speed/test-time-remeasure-2026-12-06/report.md outcome block and its docs/research/README.md index entry: does each carry a clause for the gatecli work that matches the diff, as PATTERN-research-preamble requires of a change that acts on a study?"
  - "_lym/landing/summary.md: does its .NET crash bullet match what the range's commit messages say about when the crash appeared, and does its figures table compare only passing runs, with each failed run marked?"
  - "internal/farmcore/listener.go MayStartListener doc: does it describe only what the function checks?"
---

Each entry restates the site and the question; none names a prior finding.
