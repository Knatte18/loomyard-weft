verdict: fixed

## Parent changes

## Fixes

- d81accc8d — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/shuttleengine/run.go` had grown to 1981 lines, past its ratchet of 1978. Removed three lines, all comments or blank, with no code change: a repeated comment line at the carry-over condition in `Runner.start`, the added doc line on `CarriedInstructions`, and a blank line in `Runner.start`. The package doc and the `RunState.CarriedInstructions` field doc still state both facts. The test passes on tier 2, and `./internal/shuttleengine` passes on tier 0.
- No commit — `TestReview_RealGitHub` (tier 4, `internal/prreview`) failed at `review_realgithub_test.go:61` because `git ls-remote` could not resolve the host `github.com`. That is a network outage on the host, and the change does not touch `internal/prreview`. Rerun through the gate on tier 4 at d81accc8d, it passed in 4.55s, so no code change was needed.
