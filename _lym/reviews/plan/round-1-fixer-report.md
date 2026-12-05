---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Plan round 1 — fixer report

Each finding's premise held against the code:
`junitFileName`, `junitFilePath` and `resultsFileChunks` are at `internal/farmserve/runsession.go:31-44`, and `TestResultsFileChunks` is at `internal/farmserve/results_test.go:16` in package `farmserve`;
`internal/gatecli/doc.go:556` and `docs/gate-farm.md:166` hold the lines F2 names;
`FarmLease.readRun` turns a `ReceiveResults` error into `outputErr` (`internal/gateslot/farmlease.go`), and `runFarmAttempt` maps a `lease.Run` error to a fallback (`internal/gatecli/farmattempt.go:558-559`).

## Changes

- **F1** (`_lym/plan/06-farm-results-send.md`): dropped the **Create:** section and put its four targets at the top of **Edit:** as plain glyphs.
  Added the Intent sentence saying batch 5 built the farm side and this card checks it against the spec.
  Reworded `runSession` gains -> has, `TestRunnerMode` widens -> has its subtest widened, and "once card 7 relays it" -> "through card 7's relay".
- **F2** (`_lym/plan/08-farm-junit-attempt.md`): moved `internal/gatecli/doc.go` from **Uses:** to a new **Extends:** section with `docs/gate-farm.md`.
  Added an Intent paragraph naming the `doc.go` pytest paragraph's farm addition and the `docs/gate-farm.md` line's multi-invocation junit tier.
- **F3** (`_lym/plan/08-farm-junit-attempt.md`): replaced the refused-chunk sentence with the drop-and-return-nil rule and the write-failure error.
  `TestFarmResultsFile`'s rows now assert `ReceiveResults` returns nil for the gap and the over-cap chunk.

`lym loom validate-plan` answers `ok: true` after every change, the self-check's included.
No test code changed, so no red-check applies.

## Self-check

- fix-consistency, LOW: card 6's ImpactSummary still said the run path "gains" its env entry and send. Fixed: it now says "has".
- fix-consistency, LOW: card 6 budgeted `TestResultsFileChunks` as adding 0.1 seconds though the test exists. Fixed differently: card 6 now says the test takes about 0.1 seconds of one `tier0` run, already in the tree. The overview's `tier0-budget` decision stays as it is, since it tallies the plan's tests and this test is one of them.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
