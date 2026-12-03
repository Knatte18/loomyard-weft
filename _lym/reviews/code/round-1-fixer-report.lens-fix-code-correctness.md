```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

Findings:

- **LOW.** Changed text: `waitEnd` and `readBatchWaits` in `internal/reportengine/timingwaits.go`, the "With no next commit the wait stays open" sentence, and the matching text in `doc.go` and `_lym/landing/summary.md`.
  In an in-flight run, a re-entered Weaver attempt that is still running is still counted as `batch_waiting` up to the snapshot, so F1's premise is closed only once that attempt commits.
  Evidence: `internal/weaverengine/run.go:449-453` clears `waiting` and appends the attempt, then saves without committing. The next Weaver commit of the file is `endAttempt` (`record.go:135`). Until then the branch tip holds the waiting copy, `pending` stays open, and `runWaits` runs it to `end`. `waitEnd` only runs when a next commit exists. This assumes no other commit picks up `_lym/weaver/state.json` mid-attempt, which I did not verify. The figure corrects itself after the attempt commits, and none of the changed docs mentions the gap.

I traced these and found no defect:

- **`waitEnd`.** With a wait opened at +900, a next commit at +2400 and attempts begun at +300 and +1500, it returns +1500. An unparsable `BeganAt`, a nil `waiting.Batches` entry or no attempts (Webster) leaves it at the next commit. A resumed attempt that ends `needs_parent` again closes the first wait at its start and opens a new one at the commit.
- **`readBatchWaits` loop.** A removed or undecodable copy closes a pending wait at its commit and opens none. A read error returns. A pending wait left after the loop is appended open.
- **`holdsImplementerState`.** A read error propagates. With neither file at the tip, no walk happens. With either file, both histories are walked. A tip with neither file between a rework's archive and the next generation's first state commit skips the earlier waits only until that commit.
- **`weaverengine.ParseState`.** The full-`State` decode round-trips in the new test row. Invalid JSON yields one finding.
- **F4.** `websterengine.StateRel()` yields the same path the deleted helper built, and the `weaverengine` tests passed.
- **Tests.** The `rewoven` assertion failed with each fix broken (1500 and 0 against 600).

Tool calls: none.
