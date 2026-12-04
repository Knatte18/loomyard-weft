## Fixed

All three comment-line findings, in one commit (`fix: break wrapped and over-long comment lines at clause boundaries`).
`lym loom lint-comments --base e1cad7cdc00c80a56acb64064fc25b81f1adf0f6` passes.

- `internal/gatecli/farmchoice_test.go:2`: wrapped sentence split into two sentences.
- `internal/gatecli/farmroute.go:167`: wrapped sentence split into two sentences.
- `internal/gateslot/runlog.go:160`: over-long line split into two sentences.

## Left

`lym gate test --gate darn-write` now runs, and tier1 reports failures the report did not list.
My edits were comments only, so they did not cause them.
I did not chase them.

- `internal/gateslot` `TestChooseMachine` subtests, asserted at `internal/gateslot/chooser_test.go:263`.
  Examples: `FreeSlowMachineBeatsBusyFastOne`, `HolderThatIsNoTierRunFreesNow`, `MedianOfTheTierAndGateKey`.
  Each got a non-zero `LocalRunTime` where the test wants `0s` (for example `LocalRunTime:40s`, want `0s`).
  Some also got a non-zero `FarmWait` or `LocalWait` where the test wants `0s`.
  The test and `internal/gateslot/chooser.go` disagree about what `LocalRunTime` and the waits mean.
  Either the expected values or the chooser has to change, and the record or card has to say which.
- The tier1 summary counts 21 failures, and the output was truncated in the middle, so I saw only some of the failing subtests.
  The full log is at `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261204T074050Z-tier1-2827048.log`.
  Tier0 guard passed.
