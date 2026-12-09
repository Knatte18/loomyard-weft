---
round: 1
focus:
  - "internal/beamcli/mergeparent.go, `mergeParent`: does a budget of `{max_bounces: 0}` with no `hard_max_bounces` turn the Code-Review perch off in the loom config loader and `reviewbudget`, or does a missing hard cap, or a soft cap of 0, fail validation or fall back to a default?"
  - "internal/beamcli/mergeparent.go, `deps.ParentConflicts`: is it the right signal for the answer key's 'merge has conflicts' (a trial merge, not a fetch-only or ahead/behind read), and is it wired in the production `landDeps` as well as the test fake? Is a beam only behind its parent read as no conflict?"
  - "Answer key, a beam behind its parent: does the task's Finalize landing really fast-forward the beam branch (the `merge-in` per-task `beam.pull_request` lookup and the landing code), as the new comments in `doc.go`, `mergeparent.go` and `cli.go` claim? The decision record settles that the verb itself moves no branch."
  - "Scope against the Added-after-Discussion entry: it keeps the light merge task for a beam behind its parent and a clean merge, and drops 'files no task'. Check the diff adds no verb-side fast-forward and no new gate setting, and that a conflicting merge still files today's task unchanged (budget from `CodeReviewCaps`, hard cap above soft)."
  - "The new `code_review` result key in the verb's returned map: is it rendered, documented or schema-checked anywhere else (CLI output, help text, JSON contract docs, spec) that the diff leaves out of step?"
  - "Docs landing with the change: `docs/overview.md` beam entry, `cli.go` Long help, `doc.go`. Do they follow the repository's constraints document, and do they stay true to the code, including the `land.go` comment on which verbs call `landDeps` fields?"
  - "Commit message and `mergeParentBody`: the body drops the perch sentence when the perch is off. Does the unreviewed body still instruct the darn writer correctly, and does the commit message make any agreement or improvement claim without before and after figures?"
  - "internal/beamcli/mergeparent_test.go: the table loses the `wantRounds` and `wantHard` cases and gains conflict cases. Is any assertion widened or removed (the old `OffPerchTurnedOnForOneRound` coverage is now the conflict case), and does any new case duplicate another in the table? Does the `UnreadableConflictRefused` refusal path check the right text from `rerunRefusal`?"
---

Seed pass: the diff is one commit over the merge base, confined to `internal/beamcli` and `docs/overview.md`.
The decision record's Added-after-Discussion entry fixes the design, so the focus covers whether the perch-off budget is accepted by config, whether the conflict signal is real, and whether the fast-forward claim holds.
