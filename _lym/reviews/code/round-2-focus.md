---
round: 2
focus:
  - "internal/gatecli/scope.go, `listedPackages` and its caller `computeScope`: does a guard test of an edited tier, inside the edited tier's share, still run a second time by name in the guard step; check `scanGuards` in guardscan.go and the `--card` guard step in scopes_integration_test.go."
  - "internal/gatecli/tiers_test.go, `TestPlanTierRuns` and `TestGateTest_CardScope`: after the card-scope vet step now runs tier1 as an edited tier, does any test still assert that a vet run does not count as running its tier in the not-run tiers line."
  - "internal/gatecli/cardtiers.go, `withEditedTiers`: does editing a package's support `_test.go` file, with no test function and no tier tag, select that package's higher-tier tests; does the board entry's wording, run the tier1 tests of the packages whose test files the card edits, match what the code selects."
  - "internal/gatecli/cardtiers.go, covered-package pass: with a covers chain tier2 covers 1 and tier3 covers 2, and one package edited in all three tiers, which tiers run that package; compare with `dropCovered` in tiers.go."
  - "contracts/specs/loom-plan-spec.md Per card bullet and pattern/PATTERN-test-speed.md tier table: do both describe the card call as it now behaves, running higher tiers whose test files the change edits."
---

Prior fixes in these areas are new text; judge the code as it stands.
