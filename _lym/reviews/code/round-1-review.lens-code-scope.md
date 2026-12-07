```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced every change in the diff to the goal points of the decision record and listed the goal points no change builds.

**Decisions.** The record is a decision record alone with no `Added after Discussion` entries, so the decisions are the goal points of `_lym/discussion/decision-record.md` `## Goal`:
- **G1:** while an arbiter holds a stop, the run watch does not mail the orch about it.
- **G2:** while an arbiter holds a stop, the autonomy module does not mail the orch about it.
- **G3:** the orch hears of the stop only when the arbiter hands it on or its deadline passes, and then with the arbiter's question.
- **G4:** the arbiter's "settled, nothing to answer" post is dropped, or kept as a log line only. The operator decision says the same thing as G1, G2 and G4.

**Per change:**
- **C1** traces to G1. It is `internal/dobbyengine/runwatch.go`: the `ArbiterHolds` seam, `arbiterHoldsStop`, and the held-stop return of `unread`. It also covers that file's `doc.go` bullet and the three new `TestRunWatch` rows.
- **C2** traces to G1. It is `internal/beamcli/dobbyrunwatch.go` `arbiterHoldsChildStop`, the real reader of the hold.
- **C3** is forced by C2. It moves the `Level` and `Post` seams out of `dobbydeps.go` into `runWatchDeps` and lowers the `cmd/lym/filelength_test.go` ratchet from 1424 to 1410. `dobbydeps.go` is on the PATTERN-file-length ratchet and may only shrink, so adding the new seam inline was not open.
- **C4** is forced by C2. It exports `battenshed.StopHold`, so the run watch judges the hold by batten's one rule, and updates the `battenshed/doc.go` comment.
- **C5** traces to G4. In `internal/sheddriver` the settle is logged and not posted (`logArbiterSettled`, the rename to `pendingSettled`, the file header and doc). It also drops the test rows and fields (`orchRecordedErr`, `notifyErr`, `wantNotice`) that only covered the removed post.
- **C6** is forced by C1. The `docs/overview.md` sentence on dobby's `[run watch]` lines needed updating.

Every change traces; no unrequested scope.

**Per decision:**
- **G1:** built by C1 and C2, with C3 and C4 in support.
- **G2:** no change. The diff relies on the run watch line being the only path. The summary says this, and batten's run notices were already held through `eligibleStopHold`/`StopHold` (`internal/battenshed/notice.go:356`).
- **G3:** built only in part. C1 makes the watch's line wait until the hold ends. The question itself reaches the orch through the existing driver hand-back (`internal/sheddriver/arbitrate.go`, `handBackAs` with `outcome.Question` and the refusal question). The run watch line told once the hold ends carries no question.
- **G4:** built by C5.

**Findings:**
1. **LOW · scope** · `internal/dobbyengine/runwatch.go:204-215` (`watchRun`). G3 asks that the orch hear a handed-on or expired stop "with the arbiter's question". The `[run watch]` line told once the hold ends is a plain `watchLine` with no question. The question arrives only through the driver's separate hand-back notice (`internal/sheddriver/arbitrate.go`, the `driveHandBack{Question: withTacklerQuestion(outcome.Question, …)}` hand-on path). So at hand-on the orch gets one line without the question beside the hand-back that carries it. No change ties the watch line to the arbiter's question or leaves the stop to the hand-back alone. Evidence: `runwatch.go:206-214` and `arbitrate.go`'s hand-on `handBackAs` call.

I created no throwaway repositories.

Tool calls:
1. A grep of `internal/sheddriver/arbitrate.go` lines 120–215 and the `handback` files for the question and hand-back paths. My context held only the diff hunks of `arbitrate.go`, not the hand-on and refusal question paths that G3 depends on.
