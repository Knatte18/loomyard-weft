```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were carried out as proposed (F1, F2, F4).

**Findings**

1. **MEDIUM: `harden-rubric-review.md`, the replaced bullet "No finding for a missing test alone" (F1(3)).**
   - **Summary:** replacing everything but the regression-test rule drops the hardener's own severity rule, so a missing test can now keep a campaign from converging.
   - **Removed text:** "A case the drive found no fault in needs no test of its own, so a missing test is never a finding by itself."
   - **What applies now:** the fragment allows a non-BLOCKING finding for an uncovered case that "broke before or guards something critical".
   - **Concrete case:** a drive finds no fault, and the reviewer raises a MEDIUM for an untested critical path. The rubric's classes offer no better fit than `design`. "Converged" refuses any `design` finding at MEDIUM, and "Record every finding" means it must be fixed, so another round runs for a test alone.
   - **Why it belongs in the rubric:** it is the hardener's "own grounding, classes and severity", which F1 itself said to keep. Restoring that one sentence does not restate the fragment.

2. **LOW: the reach claim in `loom-fragment-test-economy.md`'s header, the `stencils.go` doc comment and `PATTERN-test-speed.md` (F4).**
   - **Summary:** "Every brief that writes or plans tests includes it" still does not hold.
   - **Evidence:** the arbiter's fix brief says "Fix only what the stop needs … in the task's code, tests and docs" (`loom-fragment-arbiter-fix.md:9`). Neither it nor `loom-template-arbiter.md` includes the fragment.
   - **Remedy:** narrow the sentence, or give the arbiter the rule.

3. **LOW: the lens texts in `internal/lenses/template.yaml` and `sets/*.yaml` (F1(4)).**
   - **Summary:** "`loom/loom-fragment-test-economy.md` in the hub's stencils directory: read it first" gives a lens fork no resolvable path unless its context already holds one.
   - **Concrete case:** a cluster review with a literal `rubric`, which `entries_burler.go` accepts in place of `rubric_stencil`, running `test-gaps`. Nothing in the prompt names the stencils directory, which lies outside the task worktree. The old text carried the criteria itself.
   - **Unverified:** I did not check whether such a run's review prompt names the directory somewhere else.

I found no breakage in F2.

No tool calls made and no throwaway repositories created.
