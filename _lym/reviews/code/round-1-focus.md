---
round: 1
focus:
  - "internal/gatecli/farmroute_integration_linux_test.go, farmrun_integration_linux_test.go: does every assertion of the flows folded into TestFarmFlowsOnOneLiveFarm survive, with none widened, dropped or weakened (Loosened-Check rule)?"
  - "The shared flows: does any flow depend on state an earlier flow leaves (hub, listener, farm server, declared tiers, ordering of the no-farm rows before the server connects), so a subtest run alone or reordered gives a false pass or fail?"
  - "Tests that judge the farm's start or loss (listener life cycle, authentication, stalled client, and similar): do they still start a farm of their own, as the entry asks, rather than sharing the live one?"
  - "The local half of the matching flow now names this machine as host: does it still check what the test name states, a farm run matching a local one?"
  - "Scope against the Sketch: the entry asks for a shared listener and server, and one dependency fetch per package; does the diff cover the dependency fetch once per package, and is anything beyond that made?"
  - "Change description: the entry requires before and after measurements of the package on the same machine; do figures from the current code appear, with a sign the measurement ran the changed path?"
  - "Test economy: do the shared-farm subtests and any new helper duplicate coverage of existing tests, and is cleanup (listener, server, hub) correct on failure paths?"
---

Seed focus from the diff stat and commit message; no prior round exists.
