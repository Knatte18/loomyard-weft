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
  - id: F6
    disposition: fixed
---

# Round 1 fixer report

All six findings are fixed as proposed.

## What changed

- **F1** (`7e6cb9b48`): `stepLandsUnsquashedWithPushesOff` fails the first done mark, requires the error, then lands again and expects two marks.
  Red-check: with `markTaskDone` dropping the error, `TestFinalize_OverRealHub` failed with `Call() error = <nil>; want it to wrap board unavailable`.
  The unverified facts hold: the second call is Done and the parent head keeps 2 parents.
- **F2** (`7e6cb9b48`): the same step fails the read of the landed paths and asserts the record is not empty.
  Red-check: with `landedDiffEmpty` ignoring the error, the flow failed on `EmptyDiff:true`.
- **F3** (`7e6cb9b48`): three rows in `TestFinalize_StuckReasons`, for a missing parent pair, a failed records commit and a failed sandbox reap.
  Red-check: with each of the three refusals disabled, its row failed with outcome `done`.
- **F4** (`c0684be65`): `TestFinalize_OwnerChecks` requires `TransientGitTransport`.
  Red-check: with another class set in `ownerChecks` and `handedOverStop`, both transient rows failed.
- **F5** (`bedc46a70`): removed `resultByCommand`, `closureCalls` and `gateBaseCall`.
- **F6** (`c31a6621a`, `ea9cd5091`): the two stand-in rows of `loom-landing.md` are corrected; the second commit comes from the self-check.
- Change description: the kept-tests and removed-tests rows, the flow's checks and the design rule are updated.
  The figures are now 15169 test lines and 812 git calls, up from the reviewed 15126 and 780, and still below the 16744 and 1073 before the change.
  `lym loom validate-description` passes.

The last `lym gate test --guards` call passed.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW, the design rule said a row stays only for one of five mistakes, which the F3 rows are not: fixed.
- fix-code-consistency, LOW, the resolver row's files left out `verifygate_integration_test.go`: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
