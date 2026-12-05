```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced every function and branch the diff adds or changes with concrete inputs.

**Cases run**

- `withEditedTiers`, unread changes (`changesRead` false): returns `sc` unchanged. Correct.
- `withEditedTiers`, path matching for a root-module target, a nested-module target and a root target:
  - Root module `.`, target `./a`, change `a/x_test.go`: `path.Join(".", "a")` is `a`, and `path.Dir` of the change is `a`. Matches.
  - Nested module `nested`, target `.`, change `nested/n_test.go`: both sides give `nested`. Correct.
  - Root module `.`, target `.`, change `x_test.go`: both sides give `.`. Correct.
- `withEditedTiers` eligibility, checked one condition at a time: undeclared, tier0, listed, covered by a listed tier, manual, `carry: false`, `--no-carry`, no target placeholder, and words after `--` with no `{args}`. Each one excludes the tier. Because of these exclusions, `planTierRuns`'s `{args}` refusal and its filter refusal can never fire for an edited tier. Correct.
- `withEditedTiers` covered-package pass, with tier2 covering 1 and the same package `a` edited in tier1 and tier2: tier1's `a` is dropped and tier2 runs `a`. Correct.
- `withEditedTiers` covered-package pass when covers are not transitive: tier2 covers [1], tier3 covers [2], and `a` is edited in tiers 1, 2 and 3. Tier1's `a` is dropped because tier2 holds `a`. Tier2's `a` is then dropped because tier3 holds `a`. Only tier3 runs `a`, and tier3 runs neither tier1's tests nor any covered-of-covered tier. **Wrong**: package `a`'s tier1 tests never run.
- `withEditedTiers` when `sc.tiers` is nil and the scope has no own tiers: allocates the map. When the batch key's own tiers already fill `sc.tiers`, the edited numbers are never listed, so no key is overwritten. Correct.
- `withEditedTiers` stderr: `printLine` ignores a nil writer. Correct.
- `testFileTiers`:
  - File that is missing or does not parse: nil. Correct.
  - Require 5 and 1: `[1 5]`. Correct.
  - No Require call and a `tier5` tag: `[5]`. Correct.
  - No Require call and no tag (a support or helper `_test.go` file): `[0]`, so nothing is added (handler's area, not a code defect).
- `tagTiers` and `tagAddsFile`: moved verbatim, and the `go/build` import moved with them. Unchanged.
- `planTierRuns`:
  - Edited tiers join the `tiers` and `coveredTiers` maps, and `dropCovered` still sees only the listed numbers. Correct.
  - Order is listed tiers, then edited tiers, then vet, then guards. Correct.
  - The capacity hint covers both. Correct.
  - `cfg.Tier` errors for an edited number cannot happen, because eligibility requires the tier to be declared.
- `notRunTiers` and `withOtherTiers`: an edited run counts as running its tier and the tiers it covers, as the doc says. The run record's `TierList` (from `tierNumbers(plan)`) now includes the edited tier. Each edited run writes its own record with `Tier` set to that number, so `ranEveryListedTier` in `detachwait.go:120-133` still holds. Correct.
- Guard step with an edited tier and a plain `--card` call (`guardTiers` nil): `listedPackages` (`scope.go:487-510`) is built from `keptTiers` alone. A `//lym:guard` test of the edited tier inside an edited package is therefore still counted as left out by `scanGuards` (`guardscan.go:53`). It runs twice: once in the edited tier run and again in the guard step by `-run`. **Duplicate run.**

**Findings**

1. MEDIUM, design. `internal/gatecli/cardtiers.go:126-135` (`withEditedTiers` covered-package pass). The pass treats covers as transitive. A package that a covering tier holds is removed from the lower tier even when that covering tier's own share is later removed in favour of an even higher tier that does not cover the lower one. Config validation allows such a setup: `gateslot/tiers.go:329-333` only requires a covered tier to be lower. With tier2 covering [1], tier3 covering [2] and package `a` edited in tiers 1, 2 and 3, tier1's tests in `a` never run. `dropCovered` (`tiers.go:405-420`) avoids this by checking only against tiers it keeps; the fix is to test each lower tier only against higher tiers whose share still holds the package, processing from the highest tier down.
2. MEDIUM, design. `internal/gatecli/scope.go:322-323` with `listedPackages` at `scope.go:487-510`. `listedPackages` ignores `sc.editedTiers`. Under a `--card` call whose guard tiers are unrestricted, a guard test of an edited tier in an edited package runs in the edited tier run and again in the guard step. The diff's own fixture asserts this double run: `scopes_integration_test.go`, the step "--card runs a dependent package's guard…", expects `./consumer` in the tier1 run and also `./consumer -run ^(TestConsumerGuard)$` in the guard step. That breaks the guard step's own rule, "the guard tests the scope's listed runs leave out" (`guardscan.go:30-31`). The fix is to add each edited tier's share to `listedPackages`, under the edited tier's number and every tier it covers.

Tool calls:
1. Grep for readers of the run record's `TierList` and for `printLine`'s nil handling: the manifest did not cover what reads the changed `TierList`, nor `printLine`'s body.
2. Read `detachwait.go:105-140` and the `tierList` source in `run.go`: to confirm that a `TierList` now holding the edited tier does not break `ranEveryListedTier`.

I created no throwaway repositories.
