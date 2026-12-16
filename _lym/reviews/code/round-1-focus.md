---
round: 1
focus:
  - "Never-push invariant: trace every path that pushes, archives, reconciles or deletes a branch on origin (pair pushers, coalesced and anchored pushes, owed snapshot pushes, teardown, cancel, orphan, handed-over and leftover removal) and settle whether each one stays off both sides of a review pair, including when the pair is already gone, half made, or has no readable origin record."
  - "Lifetime: compare how `TaskStands`, the teardown Level seam, `landedPairStays` and the sampler's `SubjectGone` decide against the record's keep-and-tear-down rule. Settle what happens for a done, cancelled or removed board entry, a deleted branch with an open pull request, and a failed or unreachable origin or GitHub read."
  - "`sampler.land` off: settle whether the Describe, PR-Review and Finalize skips leave the run, its board entry and its pair in a sound end state, and whether a task's profile or run_settings can change `land` for a review."
  - "Code-Review perch when a profile turns it on: does it measure the diff from the merge base with the default branch to the branch tip, against the task body, and does any perch or fixer step write to the author's branch or depend on a parent branch the pair does not have?"
  - "Dobby starts and slots: does a review start ahead of the queue, past both caps, and count against no slot for as long as its run lives (not only in the tick that starts it)? Do holds, pauses and dependencies still apply as the record and `dobbyengine` docs say?"
  - "`lym review` filing: check refusals, slug derivation from a prefixed branch name, a numeric branch name, the two-write draft-then-release, and whether the task is actually started as the record asks."
  - "Removal of `lym pr` and `internal/prreview`: search the tree for leftover references in code, help, docs, PATTERN files and notices, and settle what happens to a hub that still holds review pairs or a review-pair record made by the old verb."
  - "Tests that went or changed with the removal: compare the deleted and edited tests with what replaces them and settle whether behaviour that still exists lost its check."
---

Seed pass over the decision record and a partial skim of the committed diff; nothing here is a finding.
The highest-risk area is the never-push rule, since a miss there touches another author's branch.
The "Added after Discussion" decisions replace `lym pr` with `lym review` and override the earlier design text where they differ.
