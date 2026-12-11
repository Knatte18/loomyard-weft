```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points and report unrequested scope and goal points the diff leaves unbuilt.

**Decisions** (a decision record alone; `_lym/discussion/decision-record.md` has no `Added after Discussion` entries and no `## Rulings`):
- **G1:** `lym beam ready`, `describe` and `merge-parent` act on a beam another machine owns. Fix: call `judgeLandOwners` in all three verbs (decision-record.md:6-16).
- **G2:** `lym beam merge-parent` files a task into a beam already flagged ready. Fix: refuse when the ready record stands or the run is not at its await row (decision-record.md:18-27).

**Per change:**
- **C1: shared judges.** `judgeBeamHere` and `judgeAwaitingBeam` are added in land.go:580-611. They are the means for G1 and G2, so they are forced by C2 to C4.
- **C2: `markReady` calls `judgeBeamHere`** (land.go:187). This traces to G1. It also covers a beam that is already flagged, whose leftover uncommitted record would otherwise be committed on a non-owner machine. The entry's "the flag is final" harm covers that.
- **C3: `describe` and `rewriteDescription` call `judgeAwaitingBeam`, and `judgeDescribable` is removed** (describe.go:27-56). This traces to G1, since the entry names `judgeDescribable`, which both functions called.
- **C4: `mergeParent` calls `judgeAwaitingBeam`** (mergeparent.go:37). This traces to G1, plus G2 through `judgeAwaitingRun` and `judgeNotReady`.
- **C5: the pull request verbs call `judgeAwaitingBeam`, and `judgePullRequestVerb` is removed** (pr.go:51, 158, 369, removal at 206-232). This traces to no goal point. It is forced by C1: `judgeAwaitingBeam` is the removed body under a new name, with the same call order (Machine, ReadOwners, `judgeLandEntry`, `judgeLandOwners`, `judgeAwaitingRun`, `judgeNotReady`), and keeping both would duplicate it. Behaviour does not change.
- **C6: help text** (cli.go:245, 294-301, 842-843) and **package doc** (doc.go:75, 109, 195-197). Forced by C2 to C4.
- **C7: test rows** in land_test.go:472-479, describe_test.go:138-145 and mergeparent_test.go:46-64 and 123, plus the `w.ready["b"] = false` lines at mergeparent_test.go:132 and 195 and the file header at mergeparent_test.go:3. Forced by C2 to C4.

**Per decision:**
- G1 is built by C2, C3 and C4, with C1, C6 and C7 in support.
- G2 is built by C4, with C1, C6 and C7 in support.

**Findings:** none. Every change traces to G1 or G2 or is forced by a change that does, and both goal points are built.

Tool calls: none. I created no throwaway repository.
