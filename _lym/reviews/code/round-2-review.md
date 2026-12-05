---
verdict: APPROVED
findings:
  - id: F1
    carries: F6
    severity: LOW
    class: scope
    location: internal/gatecli/cardtiers.go#withEditedTiers
    summary: the board entry asks for the tier1 tests of the packages whose test files the card edits, but the eligible closure still takes every declared, non-manual, targetable tier above tier0, so under the hub's gate.yaml a card or batch gate whose change edits a test file in a package holding tmux tests starts a tier2 (tmux, farm) run, and the plan spec's Per card bullet still says each higher tier runs
    fix: "In internal/gatecli/cardtiers.go, declare one named constant for the edited tier, `editedTier = 1`, with a doc comment saying it is the integration tier a --card scope runs over the packages where the change edits a test file. In withEditedTiers, change the eligible closure's `number > 0` to `number == editedTier`, keeping every other condition. With one eligible tier the covered-package pass (the loop over numbers that deletes packages a higher edited tier covering the lower one runs) can never remove a package, so delete it, and drop the two doc-comment lines about a higher tier covering a package from withEditedTiers. Update the cardtiers.go file header, the withEditedTiers doc comment, the scope.editedTiers field comment in scope.go, and doc.go's `# Edited tiers` section to name tier1 rather than each tier above tier0, and drop the doc.go lines about a higher such tier covering a package. In contracts/specs/loom-plan-spec.md, Per card bullet, change `It also runs each higher tier that one of those packages holds tests of, over the packages where the change edits a test file.` to `It also runs tier1 over the packages where the change edits a test file and that hold tier1 tests, unless the key lists tier1 or a tier that covers it.` and change the next-but-one line's `or the tiers the key leaves out over the packages where the change edits none of their test files,` to `or the tiers the key leaves out, tier1 aside over those packages,`. pattern/PATTERN-test-speed.md already names tier1 alone and needs no change. In internal/gatecli/cardtiers_test.go, TestWithEditedTiers: change the row `a test file naming its tier by its build tag alone adds that tier` to taggedFile(1) wanting {1: rootA(\"./b\")}; change the row `a test file whose tests name two tiers adds both` to `a test file whose tests name tier1 and a higher tier adds tier1 alone`, wanting {1: rootA(\"./a\")}; replace the two covers rows (`a package a higher edited tier covering it runs is left to that tier...` and `a package a middle tier leaves to a higher tier...`) with one row `a higher non-manual targetable tier adds nothing` whose file is requireFile(2, 6) and whose want is empty, keeping the cross-module scope-order check by giving the first row's tier1 a second package in module nested (files a/x_test.go and nested/n_test.go, both requireFile(1), wanting {1: {{dir: \".\", targets: [\"./a\"]}, {dir: \"nested\", targets: [\".\"]}}} and the stderr line naming `a, nested`); change the `words after -- leave out a tier whose command holds no {args}` row to a cfg variant whose tier1 command is `go test {targets}` with requireFile(1), or drop the row if the fixer finds no variant fits the table's shared cfg. Unverified: that each changed row fails once the code it covers is broken; check by reverting `number == editedTier` to `number > 0` and running the package's tier0 tests. The integration steps of TestGateTest_CardScope, TestGateTest_GreenCarry and TestGateTest_VetFailureNamesTheVetRun edit only tier1 test files and should need no change. Update _lym/landing/summary.md's title, opening and `Which tiers` and `Covered packages` design decisions to match."
prior:
  - id: F1
    status: resolved
    answer: listedPackages now loops over slices.Concat(keptTiers(cfg, request), sc.editedTiers), and computeScope calls withEditedTiers before listedPackages (scope.go:322-323), so scanGuards (guardscan.go:53) sees the edited share and leaves TestConsumerGuard out of the guard step; the --card step in scopes_integration_test.go expects no guard-step invocation for ./consumer, and the gatecli tier1 run passes.
  - id: F2
    status: resolved
    answer: withEditedTiers keys on the package and reads every _test.go file in it through packageTestTiers, and TestWithEditedTiers holds the support-file row.
  - id: F3
    status: resolved
    answer: the TestPlanTierRuns vet row now sets wantOtherTiers to [1, 3], so a vet run still leaves its tier in the not-run tiers.
  - id: F4
    status: resolved
    answer: the plan spec's Per card bullet and PATTERN-test-speed's tier1 row both describe the edited-tier run; the spec's remaining over-statement of which tiers run is carried in F1.
  - id: F5
    status: resolved
    answer: the covered-package pass walks from the highest tier down and only deletes packages still held by the higher tier, so with tier2 covering 1 and tier3 covering 2, tier1 and tier3 run the package, which is the same result dropCovered gives; the middle-tier row pins it.
  - id: F6
    status: open
    answer: ruled in scope by the parent, and the code still takes every eligible tier above tier0; carried as F1 with class scope.
---

### [LOW] Edited tiers still reach beyond tier1, tmux tier included

**Location:** `internal/gatecli/cardtiers.go#withEditedTiers`

**Issue:** The parent ruled F6 in scope: the record asks for the tier1 tests of the packages whose test files the card edits.
The `eligible` closure still accepts any declared tier above tier0 that is not manual, not listed or covered, and narrowable.
Under the hub's `_bolt/_lym/config/gate.yaml`, tier2 (tmux tests, `farm: true`, covers 0 and 1) meets every condition.
Fourteen packages under `internal` and `cmd` hold `tiergate.Require(t, 2)` tests.
A card that edits any test file in one of them now starts a tmux-tier run at its card gate.
Since tier2 covers tier1, that run takes the package from tier1.
The `batch` key lists 0 and 1 and goes through the same `--card` path in `computeScope`, so tier2 is added to batch gates too.
The plan spec's Per card bullet says "each higher tier", which also takes in the manual tier3 that the spec's own closing bullet says no gate runs.
Restricting the closure to tier1 settles both.

## Focus verdicts

- `listedPackages` / `computeScope` / `scanGuards`: `withEditedTiers` runs before `listedPackages`, and `listedPackages` counts the edited tiers and every tier they cover.
  A guard test of an edited tier inside the edited share runs once, in the edited tier's run.
  The `--card` guard step in `TestGateTest_CardScope` no longer names `./consumer`.
  Not a defect.
- `TestPlanTierRuns` / `TestGateTest_CardScope`: the vet row's `wantOtherTiers: []int{1, 3}` holds that a vet run leaves its tier among the not-run tiers.
  The integration step now asserts the shorter not-run line, which follows from the edited tier1 run.
  Not a defect.
- `withEditedTiers` and a support `_test.go` file: an edited support file selects the package, and `packageTestTiers` reads all of the package's test files, so the package's tier1 tests run.
  This matches the board entry's "packages whose test files the card edits".
  Not a defect.
- Covers chain tier2 covers 1, tier3 covers 2, one package edited in all three: tier1 and tier3 run the package, which matches `dropCovered`.
  Not a defect; the pass becomes dead code under the F1 fix.
- Plan spec and PATTERN-test-speed: the pattern's tier1 row is accurate.
  The spec's "each higher tier" over-states which tiers run, which F1's fix corrects.

## Notes below the incremental bar

These are not findings, since an incremental round raises new findings at BLOCKING only.

- In `TestGateTest_CardScope`, the step named "--card runs a dependent package's guard in the guard step unless a listed tier is or covers its tier" no longer shows a dependent's guard in the guard step.
  The edited tier1 run takes `TestConsumerGuard`, so the name now describes behaviour the step does not exercise.
  Under plain `--card`, no step still pins the guard step taking a dependent's guard of a tier no run covers.
- `_lym/landing/summary.md` still describes selection per edited file ("A deleted file or one that does not parse adds nothing").
  Since F2's fix, a deleted test file in a package that still holds tier1 tests does select tier1.

The gatecli tests pass at tier1 through `lym gate test --tier 1 ./internal/gatecli`: 1203 passed, 0 failed, 3 skipped.
