**Finding 1 — LOW — `internal/strandbroker/handlerfacts.go`, the `continue` after the `runnerLive` error in `brokeredRuns`**

Leaving the run out of the facts hides a possibly live run from the rule that refuses a second start.
- `decidestart.go:151-152` refuses a start only when a run with the same kind and target has `RunnerLive` true and no result.
- A run dropped because its runner records could not be listed is invisible to that rule, so a duplicate gated start on that target is admitted.
- The list verb (`decide.go:201-206`) also omits the run, instead of showing it as ended with no result.
- The failure is bounded: it needs `runproc.List` to fail for that one owner, and the Warn log records it. The old behaviour failed every verb for every caller, which is worse, and it matches the review's `fix` and the earlier F4 treatment.
- I found no case where the change is wrong, only this trade-off.
- A possible alternative is to keep the run with `RunnerLive` true. That blocks a duplicate start instead of admitting one, at the cost of showing a run that may have ended as live.

**Finding 2 — no findings.** The empty commit carries the two `Loosened-Check` trailers the review asked for, one per test, each with the `shuttleSpecOf` cause, and changes no code.

Throwaway repositories created: none.

Tool calls (1 of 6):
1. `grep` for `.Runs` and `RunnerLive` in non-test files under `internal/strandbroker`. The context lacked the consumers of `facts.Runs`.
