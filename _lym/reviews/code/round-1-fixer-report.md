---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The review's fix reads the changed test packages through a helper it left unverified; none fit, so changedTestModules maps changed _test.go paths to Go modules with the existing goModuleOf, goModulesWithNested and isModulePackage helpers. The tree-scoped arrival names unrun tests in the gate, so verifygate.go needed no change. A --guards call over explicit targets reads no change."
  - id: F2
    disposition: fixed
---

## Changes

- F1, `internal/gatecli/changereach.go`: new `isOwnCall`, `withChangedTests` and `changedTestModules`.
  A call of a `--gate` key of scope own now reads the change from the parent merge base whatever its derivation took.
  Its modules are the packages holding changed `_test.go` files, taken from the changed paths rather than from the green-narrowed derivation.
- F1, `internal/gatecli/scope.go`: `goPackagesScope` calls `withChangedTests` and `withEditedTiers` after the fold for narrowed, whole and high-risk results alike.
  `computeScope`'s explicit-targets branch calls `withChangedTests`, so the darn tree-scoped command names the tests it leaves unrun.
  Explicit targets run no tier1 beside them, and `--guards` over explicit targets reads no change.
- F1, `internal/gatecli/guardscan.go`: `scanGuards` keeps every watched guard test on a whole scope, even though that scope now read its changes.
  A self-check fork found that the new read would otherwise drop them where the derivation fell back to whole.
- F1, docs: `scope.go` (`computeScope` and the `scope.changed` field), `stepsdoc.go`, `doc.go` and `cardtiers.go` state the new reads and the `--guards` bound.
- F1, tests: the own-key step of `TestGateTest_ScopeFlows` takes a second call, `--gate darn-write ./other`, and asserts the unrun line.
  `TestScanGuards_AWholeScopeKeepsTheWatchedGuardTestsItsChangesLeaveAlone` covers the whole-scope guard scan.
- F2, `internal/shedrecipe/entries_burlerhalves_test.go`: subtest `FillsTheUnrunTestsNote` of `TestBurlerReviewEntry_RubricStencil`.
- F3 is `decision`-class and went to the parent; this report leaves it out.

Red-checks, each through `lym gate test --tier <tier>` on its package with a `-run` filter:

- `TestGateTest_ScopeFlows` (tier1): with `withChangedTests` removed from the explicit-targets branch, the new assertion failed on the missing unrun line.
- `TestBurlerReviewEntry_RubricStencil/FillsTheUnrunTestsNote` (tier0): with `notes.UnrunTests = unrun` dropped, it failed with `Unrun:\nnone\n`.
- `TestScanGuards_AWholeScopeKeepsTheWatchedGuardTestsItsChangesLeaveAlone` (tier1): with `&& !sc.whole` removed, it failed with an empty guard map.

Each break was restored, and `git diff` then showed only the intended changes.
The final `lym gate test --guards ./internal/gatecli` passed, as did the earlier call over `./internal/gatecli ./internal/shedrecipe`.
`lym loom lint-comments` reports ok.

Commits: `b49a4a766` (F2), `647018ed7` and `28b3dfbd1` (F1).

## Self-check

- fix-code-correctness: returned no findings.
- fix-code-consistency, LOW: `cardtiers.go` header and `withEditedTiers` doc still said "changed packages" — fixed.
- fix-code-consistency, LOW: `doc.go` unrun-naming sentence did not state the whole and explicit-targets reads — fixed.
- fix-code-consistency, LOW: `scope.changed` field comment did not name the narrowed-to-whole reads — fixed.
- fix-proposal, MEDIUM: a whole scope that read its changes lets `scanGuards` drop watched guard tests — fixed in `guardscan.go`, with the regression test above.
- fix-proposal, LOW: the new integration assertion covers only the explicit-targets arrival, with no assertion for the high-risk, whole or green-narrowed ones — fixed differently: no test added.
  The test-economy rule admits a test for a single case only when it broke before or guards something critical.
  The modules for those arrivals come from the same `withChangedTests` call the explicit-targets assertion exercises.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
