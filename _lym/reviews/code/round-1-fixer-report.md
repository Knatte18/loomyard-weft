---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- **F1** (`25e10393c`): `listedPackages` in `internal/gatecli/scope.go` loops over the kept listed tiers and `sc.editedTiers`, and its doc and the `listedPackages` field comment say so.
  `scopes_integration_test.go` drops the `./consumer -run ^(TestConsumerGuard)$` invocation from the first `--card` call of the guard step.
  The commit carries a `Loosened-Check:` trailer for that dropped invocation.
  Red-check: with the `editedTiers` term removed, `TestGateTest_CardScope` failed at `scopes_integration_test.go:986` on the extra guard invocation.
  The review's unverified claim holds: `TestGateTest_CardScope`, `TestGateTest_GateKeyScopes` and `TestGateTest_ComputedGoScope` pass under tier1.
- **F2, F5** (`45408ffc9`, one commit: both change `cardtiers.go`):
  - `withEditedTiers` keys on the package: for each scope package where the change edits a `_test.go` file, the new `packageTestTiers` reads the tiers of every `_test.go` file in the directory.
    A deleted or unparsable file adds nothing.
    The file header, the `withEditedTiers` doc and `doc.go`'s `# Edited tiers` section say so, and the Bound line is narrowed to a package where the change edits no test file.
  - The covered-package pass walks from the highest tier down and removes a package from a tier only when a higher tier that covers it still holds it.
  - Rows added to `TestWithEditedTiers`: a support `_test.go` with no test function over a package holding a tier1 test file; a cover chain (tier6 covers tier2, tier2 covers tier1) where a package edited in tiers 1, 2 and 6 runs in tiers 1 and 6.
    The cover-chain row needed a `tier6` entry in the test's config.
  - Red-check: with `withEditedTiers` reading the changed file alone, the support-file row failed (`map[]`, want tier1 over `./a`).
    With the ascending covers pass back, the cover-chain row failed (`map[6:...]`, want tiers 1 and 6).
    Both ran under `lym gate test --tier 0 ./internal/gatecli -- -run '^(TestWithEditedTiers|TestPlanTierRuns)$'`, together with the F3 break below.
- **F3** (`12dd1f15b`): `TestPlanTierRuns`'s `--card` vet row has `wantOtherTiers: []int{1, 3}`.
  Red-check: with `!run.vetStep` removed from `notRunTiers`, that row failed on every run (`otherTiers = []`, want `[1 3]`).
- **F4** (`7484c6f5f`): the plan spec's Per card bullet and `PATTERN-test-speed.md`'s tier1 row name the edited-tier run, as the review's `fix` key words it.
- **Self-check** (`dd61f8af1`):
  - The `editedTiers` field comment and the `computeScope` doc name the package-keyed selection.
  - The stderr line reads "the change edits test files in <packages>, so <tier> runs over those packages too", since a support or other-tier file edit can now start the run; the three tests that pin the line follow.
  - The spec bullet and the pattern cell use the package-keyed wording the same way.

Every restored break was checked with `git diff` and `git status`: the tree was clean before the self-check commit.
Final runs: tier0 over `./internal/gatecli` passed (885 passed, 0 failed); tier1 `TestGateTest_CardScope` and `TestGateTest_GateKeyScopes` passed.
`lym loom lint-comments --base 8564908b9583051bc40408aeaea9a8b56cfabdaf` reports ok.

## Self-check

Lens reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.
All four forks returned a report.

- fix-code-correctness: no findings.
- fix-consistency, LOW: `editedTiers` field comment in `scope.go` stale — fixed.
- fix-consistency, LOW: `computeScope` doc in `scope.go` and the spec's Per card sentence state the old per-file rule — fixed.
- fix-consistency, LOW: the stderr line says "tier1 tests" though a support-file edit starts the run — fixed.
- fix-affected-set, LOW: `editedTiers` comment — duplicate of the consistency finding, fixed.
- fix-affected-set, LOW: `computeScope` doc — duplicate, fixed.
- fix-affected-set, LOW: `PATTERN-test-speed.md` tier1 cell narrower than the rule — fixed.
  Its remark that the tier2 row is stale rests on the open F6 decision and is left to it.
- fix-proposal, LOW: the F4 text keyed on edited test files while F2 keys on the package — duplicate of the spec and pattern finding, fixed.
- fix-proposal, LOW: the package-wide read lets an edit of a tier0 file start a non-manual tier2 run in a package that holds tier2 tests — deferred, see below.

## Disputed

None.

## Deferred

- **Fork finding (fix-proposal, LOW): a tier0 test-file edit starts a package's non-manual tier2 run.**
  Reason: the widening to every eligible tier above tier0 is F6, a `decision`-class finding held by the parent.
  F2's package-wide read adds the trigger the fork names.
  What would close it: the parent's call on F6, restricting the eligible tiers in `withEditedTiers` to tier1 or accepting every eligible tier.

## Rulings

None.
