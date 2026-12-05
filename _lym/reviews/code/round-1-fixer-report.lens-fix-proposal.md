```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F2, F3, F4, F5) and report a concrete case where one is wrong or breaks a sibling.

**Finding 1 — LOW — `contracts/specs/loom-plan-spec.md` Per card bullet and `pattern/PATTERN-test-speed.md` tier1 row (F4 proposal).**
- Summary: the F4 text was written for the file-keyed selection, and F2's package-keyed selection makes it stale.
- The spec now says the call "runs each higher tier whose test files the change edits in one of those packages". The pattern row says "over the packages whose tier1 test files the card edits".
- After F2, `withEditedTiers` selects a package when the change edits any `_test.go` file in it, and then runs the tiers of every test file in that package.
- Case: a card edits only `a/support_test.go`, which has no test function and no tier tag. The package's `tier1_test.go` is untouched. Tier1 runs over `a`. The `TestWithEditedTiers` row for the support file pins this.
- Both sentences describe this as "test files the card edits". By their wording the case would not run.
- F2's own comment, doc.go and header text all use the package-keyed wording. The spec and pattern do not.

**Finding 2 — LOW — `internal/gatecli/cardtiers.go` `packageTestTiers` use in `withEditedTiers` (F2 proposal).**
- Summary: the package-wide read widens the run to unrelated heavier tiers.
- Case: package `a` holds `x_test.go` (tier0) and `slow_test.go` (non-manual tier2, which needs a real tmux server). A card edits only `x_test.go`. Before F2 nothing extra ran. Now tier2 runs over `a` at the card gate.
- This is the cost F6 left open, but F2's proposal enlarges it. The edit that triggers it can be to a tier0 file that has nothing to do with tier2.
- Evidence: `eligible` takes every declared, non-manual tier above tier0, and `packageTestTiers` unions the tiers of all test files in the directory.
- The review's F6 asks the parent to decide, and F2's fix text did not name this interaction.

**Not findings (cases I built that the proposals survive)**
- F5, descending walk: tier2 covers 1, tier3 covers 2, package `a` edited in tiers 1, 2 and 3.
  - Tier3 keeps `a`.
  - Tier2 loses `a`, because tier3 covers 2 and still holds it.
  - Tier1 keeps `a`, because tier2 no longer holds it and tier3 does not cover 1.
  - The new tier6 row pins exactly this.
- F1, adding `sc.editedTiers` to the `listedPackages` loop: the edited tier's `forTier` share is set before `listedPackages` runs, so its guard tests count as run only inside the packages it actually runs. A guard test of an edited tier outside the share still goes to the guard step.
- F3, `wantOtherTiers: {1, 3}`: the guard and vet runs are excluded by `notRunTiers`, so both tiers stay in the list for every run of the plan. The fixer's red check showed the row fails with the `vetStep` condition removed.

No throwaway repositories were created.

Tool calls made: none; my context already held every file I needed.
