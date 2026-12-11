```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each fix the fixer made as the review proposed (F1 test row, F2 Await doc wording, F3 summary caller list).

**Findings**

1. **MEDIUM**, about the comment the fixer added above `pollFailureRows` (`internal/gatefixer/await_test.go`, the line "The fake clock advances a second per poll, so a wait of 5s ends on the first successful poll from the sixth on.")
   - Summary: the comment gives the wrong poll. A 5s wait ends on the first successful poll from the seventh on, not the sixth.
   - Evidence: `Await` sets `deadline := clock.Now().Add(wait)` and breaks only when `clock.Now().After(deadline)` (`await.go:104`, `await.go:122`). The fake clock moves only on Sleep (`fixture_test.go:31`), and each poll sleeps one tick. So read n runs at t0+(n-1)s. Read 6 runs at t0+5s, which is not After(t0+5s), so a successful sixth read does not end the wait. The first read that can end it is the seventh, at t0+6s.
   - The row's expectations still hold: read 10 at t0+9s ends the wait, the red-check failed as expected, and the row passes. Only the comment's bound is off by one.

2. **LOW**, about the new line in the `Fixer.Await` doc (`internal/gatefixer/fixer.go:16-17`): "A run of failing polls may carry the wait past wait by at most pollFailureLimit-1 ticks; the failure is returned once the run reaches pollFailureLimit polls."
   - Summary: this exported interface's method doc depends on `pollFailureLimit`, which is unexported. Godoc readers outside the package cannot see or resolve that name.
   - Evidence: `const pollFailureLimit = 5` is unexported (`await.go:22`). The comment rules ask for a doc that stands on its own, without leaning on another named symbol. A self-contained wording would be "by a few poll ticks", or the bound in plain words.
   - The overrun bound itself holds. A failing streak that starts at or after the deadline runs at most four failing reads before the fifth read either succeeds and ends the wait, or fails and returns the error.

**F3: no finding.** The new caller list matches every production `Await` call site:
- `rowgate.go:334`, the row-gate wrap
- `weaverengine/run.go:911`, the implementer's verify fixer
- `websterengine/verifyfixer.go:137`, webster's fix-verify and fix-plan waits
- `gatecli/detachfixer.go:59`, the detached gate runner's card fixer

The new Tests paragraph in the summary matches the three rows.

I created no throwaway repositories.

Tool calls:
- One grep for `.Await(` across `internal/`, to check F3's caller list against every production call site. My context did not hold the callers.
