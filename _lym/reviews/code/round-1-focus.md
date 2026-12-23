---
round: 1
focus:
  - "Every path that asks whether a parent holds a task's work (callers of HoldsWork, parentHoldsTaskWorkAt, ParentHoldsTaskWork, landing-chain building, teardown and task-branch deletion, records-side equivalents): does each one that a beam's merge task can reach require the task's head as an ancestor, so the task branch is never deleted before the beam holds its commit?"
  - "internal/fabricengine/replay.go isBeamMergeTask and its use in parentHoldsTaskWorkAt: do its inputs (slug form, ParentWorktree, the parent's origin record) identify every merge task and only those, at each parent ref and detach-marker state it is judged at, and do they agree with how landingshed (pull request mode) and hubgeom (slug alone) identify the same task?"
  - "internal/landingshed/finalize_queue.go ownLandingCommit: is the task-branch ancestry test right for every state it is called in, including a resumed or retried run, a reused slug whose earlier landing the new task branch may or may not hold, and a task branch that is gone? What does the fallback to the parent's head then cause in its callers?"
  - "internal/fabricengine/landingchain.go BuildLandingChain: for a TrueMerge link whose merge changes no file, is a commit really written with the task head as a parent, and does the new ancestry rule behave correctly for every other TrueMerge link and every caller of the chain?"
  - "internal/landingshed/finalize_record.go landedDiffEmpty: is the merge-task exception correct given what base and landing hold at each call site, including a run that made no commit of its own?"
  - "internal/loomcli/parentpush_integration_test.go and finalize_landingrecord_test.go: would the new cases fail without the fix, for both the equal-tree case and the older same-slug landing, and do they check the task-branch survival the issue asks for?"
---

The answer key is the imported issue in the decision record; its Expected section names three outcomes:
the beam advances to the task's merge commit, no landing is reported by an older commit found by subject,
and the task branch is not deleted before the beam holds its commit.
The run has no plan, so the per-card check has nothing to run against.
