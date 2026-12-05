```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour the diff adds, name the test that pins it, and report test-economy and loosened-check findings.

**Critical behaviours and the tests that pin them**
- **A `--card` call runs the higher tier whose test files the change edits, over those packages.** This is the fix for the bug: without it a broken integration test lands. Pinned by `TestWithEditedTiers`, rows 1–3 (internal/gatecli/cardtiers_test.go:265-283). It is also pinned end to end by `TestGateTest_CardScope` at internal/gatecli/scopes_integration_test.go:982-985 and :1050-1065.
- **A manual tier is never started by a card.** A manual tier spends tokens or reaches the network. Pinned by the `TestWithEditedTiers` row "a tier a listed tier is or covers, a manual tier and a tier whose command takes no targets add nothing" (cardtiers_test.go:300-305).
- **A package left to a higher edited tier that covers it, so it is not run twice; shares keep scope order across modules.** Pinned by the `TestWithEditedTiers` row at cardtiers_test.go:285-292. That row uses only transitive covers, so no row checks covers that are not transitive. The correctness of that case belongs to the code-correctness lens.
- **An edited tier runs after the listed tiers and before the vet runs.** Pinned by the new `TestPlanTierRuns` row (tiers_test.go:352-356) and by the argument order in the integration step at scopes_integration_test.go:1053.
- **An edited tier's run counts as run in the not-run line.** Pinned by scopes_integration_test.go:1056-1062.
- **The run record's tier list holds the edited tier.** Pinned by `TestGateTest_VetFailureNamesTheVetRun` (scopes_integration_test.go:1562-1563).
- **An edited tier's green run is carried on an unchanged tree.** Pinned by `TestGateTest_GreenCarry`, whose carried count goes to 4 (scopes_integration_test.go:1551-1552).
- **Moving `tagTiers` and `tagAddsFile` leaves vet planning unchanged.** Pinned by the existing vet rows of `TestPlanTierRuns` (tiers_test.go:344) and the vet invocations in `TestGateTest_CardScope`.
- **A vet run does not count as running its tier in the not-run line.** No test pins this any more (finding 1).

**Findings**

1. **MEDIUM, design (loosened check).** Location: internal/gatecli/scopes_integration_test.go:1056-1062.
   - The diff removed the only assertion that a vet run does not count as running its tier in the not-run line.
   - Before the diff, the step expected `tier1, tier2, …` and said it names tier1 "since its vet run does not run the tier". After the diff that step runs tier1 as an edited tier, so its line leaves tier1 out and no longer checks the vet rule.
   - No other test holds this behaviour. `TestPlanTierRuns` checks `wantOtherTiers` only on rows without vet runs (tiers_test.go:146-172). `TestTierNumbers` (tiers_test.go:707-719) tests `tierNumbers`, not `notRunTiers`. The other integration step that checks the not-run line (scopes_integration_test.go:1079) plans no vet run.
   - No `Loosened-Check:` trailer is on the commit.
   - Fix: add `wantOtherTiers` to the vet row at tiers_test.go:344, expecting tier1 and tier3 among the other tiers even though their vet runs are planned. That restores the check at tier0. It could also go on the new edited-tier row at tiers_test.go:352, expecting tier1 left out and tier3 named.

No narrow tests need merging. `TestWithEditedTiers` covers a selection rule no existing test covers, as one table at tier0. The new `TestPlanTierRuns` case is a row in the existing table. The fixtures (`requireFile`, `taggedFile`) build inputs, not expected values, so nothing is tautological.

Tool calls:
- `sed` of tiers_test.go:700-735: to check whether the `vetStep` entry at :714 asserts the not-run rule. It is `TestTierNumbers`, so it does not; the manifest had only the grep hit.
- grep of `wantOtherTiers` and vet `want` lines in tiers_test.go: to find which plan rows assert other tiers. The manifest did not list them.
- `sed` of tiers_test.go:145-175: to read those `wantOtherTiers` rows, which no vet run appears in. The manifest lacked them.

I created no throwaway repositories.
