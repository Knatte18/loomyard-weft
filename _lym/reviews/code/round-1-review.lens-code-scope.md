```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision that asks for it.

**Per change**
- C1, the 10 lines added to the `Loosened checks` bullet (`contracts/stencils/loom/loom-rubric-code-review.md:95-104`). It traces to G1 and A1.
  - It limits a loosened-check finding's fix text to evidence the fixer can reach.
  - It bars figures that only a run of the review base could give, such as a removed case's time.
  - It adds the MEDIUM `decision` deferral for when no reachable figure exists.
  - The deferral is within the bullet that A1 names, and it settles what a fixer does once the per-test time can no longer be cited. That makes it part of building G1, not extra scope.

There are no other hunks. `git diff --stat` shows one file with 10 insertions and no test file.

**Per decision**
- G1, the Goal: "the review instructions cite data the gate and remeasure outputs do not produce… either the gate log or the remeasure report should record per-test times, or the review finding should stop citing them". C1 builds it through the second option: the rubric bullet now forbids citing a removed case's per-test time (lines 99-100).
- A1, the Added after Discussion entry "No test seam: the fix is rubric prose only". C1 builds it: only the `Loosened checks` bullet of the named stencil changes, and no test is added, as the diff stat shows.

**Findings**
None. Every change traces to a decision, and every decision has a change that builds it. Nothing outside the bullet is touched. "Scope against the answer key" holds in both directions.

Tool calls: none. My context already held the diff, the decision record, the diff stat and the full stencil. No throwaway repositories were created.
