```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a Goal point of the decision record.

**Decisions.** The record holds only `## Goal`. It has no `Added after Discussion` entries and no rulings.
- **G1:** give the dobby's run view a fact that a review's subject is gone.
- **G2:** read that fact through `reviewtask.TaskStands` at the leftover teardown's backoff.
- **G3:** `leftoverKind` returns a kind for a halted review with that fact.
- **G4:** that kind is torn down locally, as a landed review is.

**Per change:**
- **C1** (`internal/dobbyengine/passes.go`, `RunView.Review`; `internal/battencli/dobbyreads.go:373`, which sets `view.Review` from `entry.OriginBranch != ""`): traces to G1 in part. It carries that the run is a review, not that its subject is gone.
- **C2** (`internal/dobbyengine/leftover.go`, the `LeftoverHaltedReview` constant, the new `case` in `leftoverKind` and its doc line): traces to G3. The kind is returned on `Halted && Review`, without the subject-gone fact.
- **C3** (`internal/beamcli/landedpair.go`, `leftoverPairStays`, `haltedReviewPairStays`, `haltedReviewPairStands`; the `tearDownLeftover` rework in `dobbydeps.go`): traces to G2. `TaskStands` is read in the teardown, which the leftover backoff paces. Moving the keep choice into `landedpair.go` is forced by the file-length ratchet, as the summary says.
- **C4** (`dobbydeps.go:801`, `Landed` set for `LeftoverHaltedReview`): traces to G4. `pairteardown`'s `removalOf` turns a review pair's removal local, with a snapshot.
- **C5** (`dobbyengine/doc.go`, the leftover bullet): forced by C2 and C3, because the package doc describes leftover kinds.
- **C6** (`doc.go`, the halt-event, view-carries and told-geometry lines compressed): forced. The base file had 1000 lines, C5 adds two lines, and `PATTERN-file-length` caps the file at 1000, so the net change must be zero. No meaning is dropped.
- **C7** (`cmd/lym/filelength_test.go`, ratchet entry 1267 to 1266): forced by C3 shrinking `dobbydeps.go`, since the ratchet lowers an entry as its file shrinks. It is no loosening.
- **C8** (`leftover_test.go` rows and `haltedReviewRun`): forced test for C2.
- **C9** (`dobbyleftover_integration_test.go` halted-review pair, sampler recipe seed, `requireKept` generalised): forced test for C3 and C4.

**Per decision:**
- **G1:** C1, partly. The fact it carries is "reviews a branch", not "subject gone".
- **G2:** C3.
- **G3:** C2, partly. It gates on Review, not on subject-gone.
- **G4:** C4.

**Findings**

1. **Severity LOW, class scope.** Location: `internal/dobbyengine/passes.go` (`RunView.Review`), `internal/dobbyengine/leftover.go:111`, `internal/battencli/dobbyreads.go:373`.
   - Summary: the run view carries "the run reviews a branch" instead of the Goal's subject-gone fact. `leftoverKind` returns `LeftoverHaltedReview` for every halted review, and the subject check moves into the beamcli teardown as a `PairKeptError` keep.
   - Evidence: the decision record's `## Goal` reads "give the dobby's run view a fact that a review's subject is gone … and let leftoverKind … return a kind for a halted review with that fact". The diff's `case run.Run == runfsm.Halted && run.Review:` is at `leftover.go:111`.
   - Behaviour matches the Goal: the pair goes only once `TaskStands` is false, read at the backoff. The visible differences are a `teardown <slug> kept:` log line once per episode, and a teardown in flight while a halted review's subject stands.
   - The change description's "Design decisions" gives the reason (the view is built every tick, and `TaskStands` reads origin and possibly GitHub). No ruling records the departure.
   - Fix: keep the code and get the departure ruled by the parent. Otherwise, rename and re-document `Review` so the record's Goal wording and the code agree.

No change traces to nothing, and no Goal point is left unbuilt.

Tool calls: none. Context already held every file this lens needed. No throwaway repository was created.
