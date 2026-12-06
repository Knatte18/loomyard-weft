---
round: 1
focus:
  - "internal/farmcore (listener.go, placement.go): does it do no I/O, as the Goal asks, and do its decisions match the logic moved out of internal/gatecli/farm.go, farmroute.go and farmssh.go?"
  - "internal/gatecli/farm*_test.go and farmrun_integration_linux_test.go: is every behaviour the removed or merged tests pinned still covered at the cheapest tier, by a named test in the diff or already on the base?"
  - "Removed or reduced assertions in tests that exist at the review base: does any commit carry a Loosened-Check trailer with a measured cause, or is the assertion kept elsewhere?"
  - "Shared live farm in the integration tests: is state leaked between tests, are cleanup and failure paths handled, and does each test still check what its name and doc comment say?"
  - "Commits 3a47b3115, d3bf67998 and fa1524166: does the net diff of the revert pair leave the two heavy-tree units held in every farm test as the last commit states?"
  - "Change description (_lym/landing/summary.md): does it give before and after tier1 and tier2 timings from two runs each, taken by a command that reached the changed path, as the Goal's How asks?"
  - "pattern/PATTERN-leaf-packages.md and docs/overview.md: do the doc changes follow the repository's constraints and avoid naming the tooling that wrote them?"
  - "Test economy in internal/farmcore tests: per-helper or duplicated tests, and tautological expected values computed by the code under test."
  - "Merge danger section of the change description: does the called door and blast radius fit a refactor of the gate farm routing and listener?"
---

Round 1 seed from the decision record's Goal (a decision record alone) and the diff stat of the review range.
