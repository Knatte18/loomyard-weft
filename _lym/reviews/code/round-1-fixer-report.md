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
---

# Fixer report — code round 1

All four findings touch `internal/shedverbs/loop.go`, `loopwait.go`, `doc.go` or their tests, so they form one group and land in one commit, `b09fba259`.

## Changes

- **F1** (fixed as proposed).
  `runLoop` sets `unrecorded` when `WriteFailedStop` fails.
  After the interrupted record is written, it clears the step map's `kind` and `transient`, so the envelope carries no kind.
  The step record on disk keeps its kind.
  `loopExitStop` sets `step["kind"] = ""` before `output.ErrFields` when the write failed.
  The two new subtests now assert `env["kind"] == ""`.
  The doc.go package doc, the `runLoop` and `loopExitStop` comments and `_lym/landing/summary.md` now say the empty kind is what makes the stop hard.
  The summary's design decision was rewritten to match.
  The commit message of the earlier commit stays as it is, because a pushed commit is never amended.
  The change description carries the corrected claim.
- **F2** (fixed as proposed).
  `unrecordedStopError` now ends with its own `way forward:` clause, after `unrecorded stop: <stopText>`.
  Its comment and both subtests' `wantSuffix` follow the new order.
- **F3** (fixed as proposed).
  `loopExitStop` opens `obj.Detail` with `error: <errText>` when the write failed.
  `AfterInterrupt` still receives the original detail.
- **F4** (fixed as proposed).
  The claims at `doc.go`, `loop.go` (`runLoop` and `unrecordedStopError` comments), `loopwait.go` and `_lym/landing/summary.md` now say the error names the write's error.
  They no longer say it opens with it.
  `lym loom validate-description` passes.

Red-check:
- I removed `res.full["kind"] = ""` in `runLoop` and `step["kind"] = ""` in `loopExitStop`, then ran `lym gate test --tier 0 ./internal/shedverbs` filtered to the two tests.
- `TestLoop_FailureStopLeavesStatusFailedUnlessBusy/a_failed_write_of_the_stop_makes_it_a_hard_stop_naming_the_write_error` failed with `exit/kind/transient/stop = 1/producer//error`.
- `TestUntilStop_DeadLoopStopsLoopExited/a_failed_write_of_a_dead_loop's_stop_makes_it_a_hard_stop_naming_the_write_error` failed with `exit/kind/stop = 1/interrupted/interrupted`.
- After restoring both lines, `git diff` showed only the intended changes and the package gate passed.

Gate: `lym gate test ./internal/shedverbs ./internal/loomcli ./internal/stencil` passes (0 failed).
`lym loom lint-comments` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the driver stencil's error-envelope line and its no-kind bullet did not cover an unrecorded stop.
  Fixed as proposed in `contracts/stencils/shed/shed-template-driver.md`, commit `0974eba18`.
- fix-code-consistency, LOW: the doc.go dead-loop paragraph's `loop.detail` sentence left out F3's opening error line.
  Fixed as proposed, commit `74eb74b4c`.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
