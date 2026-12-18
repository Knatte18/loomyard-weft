---
round: 5
focus:
  - "Card 9 (`_lym/plan/09-peer-service-discovers.md`): read its **Edit:** list against the landed test in `lymnet/farmserve/peerservice_test.go`, which is in package `farmserve_test`. Settle whether every test ref the card edits names an existing glyph, and whether its InWSL Intent covers the same checks as `wslDistro` in `internal/peercli/start.go`, the kernel release included."
  - "Card 12 (`_lym/plan/12-peer-join.md`): read `runJoin` and `lackingRootSteps` in `internal/peercli/start.go`. Settle whether the card's **Uses:** and Intent route the lacking root steps through that helper. Also settle whether any agent address the card prints is formed through `internal/agentname` with no literal hub shortname (PATTERN-agent-addressing)."
  - "Card 6 (`_lym/plan/06-package-lines-name-peer-start.md`): read `farmInstallCommand` in `internal/gatecli/farmlacking.go` and its callers `runFarmPair` and `farmLackingWarning`. Settle whether the card edits and names it. Then settle whether the reworded way forward is true for every package a lacking line can name, given what an offer carries (`gate.farm.packages`) against `farmSetupPackages` in `internal/gatecli/farmssh.go` and `provisionPackages` in `lymnet/farmserve/provision.go`, which add toolchain library packages."
---
Focus is the sites that round 4's fixes touch. Treat all other cards as settled unless a fix changed them.
