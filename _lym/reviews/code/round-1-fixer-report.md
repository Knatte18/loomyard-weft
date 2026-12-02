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

- **F1** (`3ce6fd560`): `HeadOnOrigin` in `internal/fabricengine/warpforward.go` now uses `originRefPrefix+branch`.
- **F2** (`6b2c72d4a`): `spentGateOf` in `internal/landingshed/fixerrun.go` sets `ranNoTest` only when the log holds no `gateslot.FailureReportHeader` line.
  The `ranNoTest` field comment names the failure report, on one line, after the gate flagged its first two-line wrap (follow-up commit).
  Read `internal/gatecli/failurereport.go`: `renderFailureReport` returns nil with no failed runs, so the header never prints without a listed run, and the header check is safe as proposed.
  New row in `TestFixerRun_Outcomes` (a log holding only a failure report with a `lint comments` run).
  Red-checked: with `!reported` neutralised, that row failed on `haltReason()`, which said "failed before it ran any test".
- **F3** (`fa6cf6251`, `b42b14463`): the deploy run again writes to its own log (`deployRetryLogFileSuffix`), and the wayForward names the log of the deploy it reports.
  The self-check's fix-proposal lens showed the review's stated issue (the Stuck reason never says a deploy ran and failed) was left open when the second wait ends Stuck.
  The follow-up appends "the first deploy failed with exit code N, log: <path>" to that held reason, a pause excepted.
  New row `DeployFailedThenOriginNeverHoldsTheTipNamesTheFirstDeploy` in `TestLand_DeployWaitsForThePush`.
  Red-checked: with the append disabled, that row failed on the reason.
- **F4** (`c67c4a3e5`): `docs/overview.md` describes the push request, the 10 min wait for origin, the halt on a missing tip and the one deploy retry.
- **F5** (`a052df0ea`): the `FailureRecordPath` comment in `internal/landingshed/fixer.go` and the failure-record sentence in `internal/landingshed/finalize.go` now match the behaviour.

Gate: `lym gate test` over `./internal/landingshed`, `./internal/battenshed` and `./internal/fabricengine` passed, and `./internal/battenshed` passed again after the follow-up.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW, F3: the Stuck reason of the second wait never names the first failed deploy. Fixed (follow-up commit, above).
- fix-affected-set: no findings.
  It noted six other `"refs/remotes/"+originRemoteName` literals in code this diff does not touch, which is out of scope under the rubric.

## Disputed

None.

## Deferred

None.

## Rulings

None.
