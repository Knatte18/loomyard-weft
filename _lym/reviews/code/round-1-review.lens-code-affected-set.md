```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changes force outside the lines it touches.

**Per change, the set found:**

- **`withEditedTiers` adds edited-tier runs to a `--card` scope.**
  - Callers: `computeScope` (scope.go:322) is covered; `planTierRuns` (tiers.go:126/150) is covered.
  - Readers: `listedPackages` (scope.go:487–510) reads `keptTiers` only. It is not updated: the guard step still runs a guard test that the edited tier's run also runs.
  - Tests: `TestWithEditedTiers`, the new `TestPlanTierRuns` row and the card-scope integration steps are covered.
  - Docs: the gatecli doc's `# Edited tiers` section is covered.
  - Docs not updated:
    - `contracts/specs/loom-plan-spec.md:340-344` ("Per card") is stale.
    - `pattern/PATTERN-test-speed.md`'s tier table says tier1 "runs in the keys that list it", which is now incomplete.
  - The gatefix stencil's re-run labels (`tier&lt;N&gt;`) still fit an edited tier's run: covered.
- **Not-run line semantics and the `notRunTiers` doc** ("no tier run of the call").
  - The gatecli doc:72–77 is covered.
  - The integration step's not-run line changed and is covered. The vet-does-not-count assertion is still held by `tiers_test.go:714`.
  - `loom-plan-spec.md:344` ("names the declared tiers it did not run") is still accurate.
- **Run record tier list now holds edited tiers.** `TestGateTest_VetFailureNamesTheVetRun` is covered. `TestGateTest_GreenCarry`'s carried count is covered. The green entries of a narrowed run are not whole, so `newestWholeAncestor` is unaffected (green.go:260).
- **`tagTiers`/`tagAddsFile` moved to `cardtiers.go`.** Their one caller (scope.go:293) is unchanged. The `go/build` import was dropped from scope.go. No stale reference.
- **Ratchet entry for `scope.go` dropped.** scope.go is now 981 lines, under the cap. tiers.go is 615 and cardtiers.go 186. PATTERN-file-length is satisfied.
- **Commit message.** The `Root-Cause:` trailer names the source defect (`planTierRuns` gave a card scope only the listed tiers), which the diff removes. There are no `Pattern-Departure:` or `Loosened-Check:` trailers, and none is needed: the changed assertions follow new behaviour, not loosening.
- **Declared PATTERN changes.** None are declared, so there is nothing to land.

**Findings:**

1. **MEDIUM, design.** Location: `internal/gatecli/scope.go:323` (`listedPackages`, scope.go:487–510) and `internal/gatecli/scopes_integration_test.go:986-989`.
   - `listedPackages` builds the packages where the listed runs run each tier's tests from `keptTiers` alone, after `withEditedTiers` has added runs.
   - So a guard test of an edited tier inside the edited share runs twice: once in the edited tier's run and again by name in the guard step.
   - The updated integration step pins this. `TestConsumerGuard` is tier1 in `./consumer`, and the expected runs include `[]string{"./consumer"}` (tier1) and `[]string{"./consumer", "-run", "^(TestConsumerGuard)$"}` (guard step).
   - The gatecli doc (doc.go:331) says the guard step covers only guard tests "which the listed runs skip".
   - Fix: count each edited tier's share in `listedPackages`, and drop the guard-step invocation from that step's expectation.
2. **MEDIUM, consistency.** Location: `contracts/specs/loom-plan-spec.md:340-344`.
   - The "Per card" paragraph says the card call "runs every tier the key lists over them alone" and "does not test … the tiers the key leaves out".
   - Under the diff, a card call also runs each higher tier whose test files the change edits in a scope package.
   - The spec that describes the card gate is now stale, and the diff does not update it.
3. **LOW, consistency.** Location: `pattern/PATTERN-test-speed.md:13`.
   - The tier table says tier1 "runs in the keys that list it". A card gate now also runs tier1 over the packages whose tier1 test files the change edits.
   - This is the background doc that describes when each tier runs, and the diff leaves it out of date.

Tool calls:
1. Grepped docs, the pattern files and the stencils directory for not-run and is-or-covers wording, because my context had no doc or stencil search.
2. Read the gatecli doc's vet, edited-tier and guard-step sections and listed stencils naming tier0, because the manifest held only the diff hunks of doc.go.
3. Grepped the candidate stencils and the plan spec for tier0/tier1 wording, to find card-gate descriptions.
4. Read `gatefix-body-card.md`'s re-run labels and `loom-plan-spec.md`'s "Per card" section, to check whether they still hold.
5. Searched the stencils and spec for card-gate tier guidance, to confirm no other stale site.

I created no throwaway repositories.
