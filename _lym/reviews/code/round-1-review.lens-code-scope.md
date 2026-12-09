```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the decision record's goal points and its Added-after-Discussion entry.

**Decisions**
- G1: when the beam's tip is an ancestor of the parent, fast-forward the beam branch, after the gate when the hub wants one, and file no task. The added entry overrides this point.
- G2: a merge with no conflicts lands as a light run without the Code-Review perch.
- G3: only a merge with conflicts files today's darn task.
- A1 (Added after Discussion, parent): a beam behind its parent and a clean merge both file the light merge task with Code-Review budget 0. Its Finalize lands the merge, "a pure fast-forward when the beam is behind". A conflicting merge files today's task with the perch on. "Files no task" is dropped, and the verb itself moves no branch.

**Changes → decisions**
- C1, `mergeparent.go` `mergeParent`: reads `ParentConflicts`, sets budget `{max_bounces: 0}` unless the merge conflicts, and keeps the `CodeReviewCaps` budget with its hard cap on a conflict. Traces to G2, G3 and A1.
- C2, `mergeparent.go` `mergeParentBody(…, reviewed)`: drops the perch's instruction line when the perch is off. Forced by C1, since that line would instruct a perch that does not run.
- C3, `mergeparent.go` result key `code_review`: traces to no decision. It is a small reporting addition beside C1 and is not forced by any traced change.
- C4: the `ParentConflicts` refusal goes through `rerunRefusal`. Forced by C1, as the error path of the new read.
- C5: comments and help text in `doc.go`, `mergeparent.go`, `cli.go` and `land.go`, plus `docs/overview.md`. Forced by C1, as docs it makes stale. They also add a claim that "for a beam only behind its parent, the landing fast-forwards the beam branch", which traces to A1's "pure fast-forward" wording.
- C6, `mergeparent_test.go`: table rows for conflict, clean and unreadable conflict reads. Forced by C1.

**Decisions → changes**
- G1: no change, correctly, because A1 overrides it.
- G2: C1 and C2.
- G3: C1.
- A1, light task with budget 0 for a behind or clean beam, conflict task unchanged: C1.
- A1, "its Finalize lands the merge, a pure fast-forward when the beam is behind": no change builds this. C5 only claims it.

**Findings**

1. **MEDIUM · scope** · `internal/beamcli/mergeparent.go:75` (also `doc.go:37`, `cli.go:19-20`)
   A1 says Finalize lands a behind beam as a pure fast-forward. The diff changes no landing code; it only asserts this in comments and help.
   - The single landing path always merges with `NoFastForward: true` (`internal/landingshed/finalize.go:725`, comment: "A merge that does not squash never fast-forwards").
   - The queue path's true merge writes a commit with two parents (`internal/fabricengine/landingchain.go:77-81`).
   - So the beam gets a merge commit, not a fast-forward.
   - Either the A1 point is unbuilt, or, if a merge commit is acceptable, the wording should drop the fast-forward claim. Choosing between them is a call on the answer key's wording, which is the parent's to make.
   - Evidence: `finalize.go:725`, `landingchain.go:77-81`.

2. **NIT · scope** · `internal/beamcli/mergeparent.go:105`
   The new `code_review` key in the verb's result traces to no goal point or added entry, and no traced change forces it.
   - It is a minor addition that reports the C1 decision.
   - Keep it only if it is seen as part of C1's output; otherwise it is unrequested.
   - Evidence: diff `002-internal-beamcli.diff:125`.

The ownership of the landing comments' factual truth overlaps with other lenses. I report finding 1 here only as an A1 point that no change builds.

Tool calls:
- Read `internal/fabricengine/landingchain.go:60-100` to confirm whether the queue (batch) landing path's true merge can fast-forward. The manifest held only its grep line, not the body.

No throwaway repositories created.
