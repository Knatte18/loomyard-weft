```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to the goal points of the board entry under `## Goal`.

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the three goal points:
- **G1:** log a failed board-tidy step once per episode instead of returning its error.
- **G2:** record the owned-elsewhere landing notice as an open step.
- **G3:** restore the previous reading as `watch.Last` when a run-watch line is dropped.

**Per change:**
- **C1** `loop.go`: the `tidyFailures` field, `tick` logging the tidy error through Fail/Recover, and the `tick` doc comment. Traces to G1.
- **C2** `doc.go` tidy bullet (the failure is logged once per episode, and the line is posted again on the next tick). Forced by C1, since the package doc describes the tidy step.
- **C3** `tidy_test.go`, new subtest of `TestCountLandingsAndTidy`. Forced by C1, as its regression test.
- **C4** G2 work across several files. Traces to G2:
  - `state.go`: the `LandState.ParentElsewhere` field and its comment.
  - `land.go`: in `landBeam`, the closed-step check now leaves `ParentElsewhere` steps open, and the owner notice is posted once per episode with `LandState{ParentElsewhere: true}`.
  - `land.go`: the `recordLand` and `landBeam` doc comments.
  - Commit 2078273, which only wraps the comment.
- **C4a** `land.go:112`: in the review-wait branch, a `ParentElsewhere` step no longer counts as closed. Forced by C4: once the new step is open, this branch would otherwise read it as a closed episode and swallow a later review-wait notice.
- **C5** `doc.go` landing bullet and the `land_test.go` owned-elsewhere subtest, which now continues past the adopt. Forced by C4, as its doc and regression test.
- **C6** `runwatch.go`: the `OwedWatchLine.Before` field, `watchRun` recording `Before: last`, and `postWatchLines` restoring `line.Before` as `watch.Last` on a drop after failed posts. Traces to G3.
  - It also clears `StatusSeen` and `ChildSeen`. The goal does not name this, but the fix needs it: the restored reading's child part predates the stop, so without a fresh child read a child-side stop would stay hidden. Counted as part of building G3.
- **C6a** `doc.go` run-watch bullet, the `postWatchLines` doc line, and the renamed and rewritten `TestRunWatch` row. Forced by C6, as its doc and regression test.
- **C7** `docs/research/README.md` index entry and the `bug-hunt-sessions.md` preamble outcome. Forced by the three fixes under `PATTERN-research-preamble`, since a change that acts on a study updates its preamble and index entry. The study files all three slugs as its faults (`docs/research/bug-hunt-sessions.md:46`, `:49`, `:56`).

**Per decision:**
- **G1:** C1, with forced C2 and C3.
- **G2:** C4, with forced C4a and C5.
- **G3:** C6, with forced C6a.
- **Forced by all three, through the study rule:** C7.

**Scope notes, none raised as findings:**
- G3 restores only when the dropped line is the run's only owed line (`len(owed) == 1`), and a line dropped for age keeps its reading. The goal speaks of the drop after three failed posts, which the diff covers. Whether the `len(owed) == 1` narrowing loses a stop is a correctness question, which the correctness lens owns.
- No change goes beyond the goal, and every goal point has a change that builds it.

**Findings:** none.

Tool calls:
1. `grep docs/research/bug-hunt-sessions.md` for the three slugs, to confirm the study files them as its faults so C7 is forced. My context held only the study's preamble lines from the diff.

No throwaway repositories created.
