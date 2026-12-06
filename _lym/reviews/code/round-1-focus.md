---
round: 1
focus:
  - "internal/gatecli/*_integration_test.go versus the base: does each live-hub test the diff cuts have its decision covered by a gatecore tier0 row or a kept broad test, and is any assertion widened or removed without a Loosened-Check trailer?"
  - "internal/gatecore (new package): does it do no I/O, and do gatecli's scope.go, only.go, run.go, status.go, tierrun.go and guardscan.go behave as before once they call it, with no changed refusal text or exit classification?"
  - "TestFarmListenAuthenticatesTheFarm: is the corrupt-token loop restored for \"11\" and a 64-character non-hex token, each written to the token path with the 'holds no farm token' refusal asserted?"
  - "Work item three: do the commit messages or the change description carry before and after timings from the stated lym gate test command, two runs per tier, with a sign the command reached the changed path?"
  - "Test economy in internal/gatecore/*_test.go: duplicated rows across files, per-helper tests the public-surface tests cover, and tautological expectations computed by the code under test."
  - "pattern/PATTERN-leaf-packages.md and any doc the diff changes: does it name the tooling that wrote the change, and does the declared PATTERN change land if the directive declares one?"
---

Seed focus from the decision record's Goal (non-farm live tests moved to I/O-free code, corrupt-token loop restored, timing measured)
and the diff's file list.
