# Cut the shuttle engine's tests by 60%

`test-cut-shuttle` · Task · enhancement, testkit · draft

## Goal

Delete at least 60% of the test code lines in the packages this task touches, as the operator asked on 2026-12-19 ("vi kunne slettet 66% av all testkode").

## Method

- Per package, keep a few broad flow tests that walk the package's main paths, as 42172d7c2 did for the fabric engine.
- Delete narrow tests whose code paths a kept flow already runs, tests that re-check a rule a lower package tests, and tests that pin wording, ordering or one past finding.
- Fold a narrow test into a flow only when it covers a path no flow reaches; never add a new test file.
- Delete test helpers and fixtures nothing uses after the cut.
- Measure each package's statement coverage at tier1 before and after through `lym gate test` with `-cover`.

## Done when

- The touched packages' `_test.go` lines fall by at least 60%.
- No package's statement coverage falls by more than 5 points.
- Every gate passes.

## How to run it

The change is wide: hand each package to its own subagent, then join their results.