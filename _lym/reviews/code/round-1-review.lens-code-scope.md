```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Goal points** (from the board entry's `## Goal`; the record has no `Added after Discussion` entries):
- **G1:** Rewrite the patterns' test rules (`PATTERN-refusal-way-forward`, `PATTERN-test-speed` and any other pattern that asks for one test per case) so that one broad test reaches many behaviours and refusals, and no rule asks for a test per refusal, branch or key.
- **G2:** Leave `PATTERN-fabric-core`'s Tests section to `fabric-engine-redesign`.
- **G3:** Rewrite the five rubrics (`loom-rubric-code-review`, `loom-rubric-plan-review`, `loom-rubric-discussion-review`, `burler-fix-check-rubric`, `harden-rubric-review`) so a missing test for a single case is never BLOCKING and a review may ask to merge or drop narrow tests.
- **G4:** Change text only, no Go code.

**Per change:**
- **C1** `pattern/PATTERN-test-speed.md` test economy section and its `PATTERN.md` index line → G1.
- **C2** `pattern/PATTERN-refusal-way-forward.md` testing bullets and its `PATTERN.md` index line → G1.
- **C3** `contracts/specs/refusal-spec.md` status note and the `## Reaching tests` section → forced by C2. The pattern defers to "that spec", and the spec held the rule that every refusal gets its own test.
- **C4** `contracts/stencils/loom/loom-rubric-code-review.md` Test economy → G3.
- **C5** `contracts/stencils/loom/loom-rubric-plan-review.md` Test economy and Reachability → G3.
- **C6** `contracts/stencils/loom/loom-rubric-discussion-review.md` do-not-flag bullet and the "A test asked per case" bullet → G3.
- **C7** `contracts/stencils/burler/burler-fix-check-rubric.md` two new not-a-finding bullets → G3.
- **C8** `contracts/stencils/harden/harden-rubric-review.md` "No finding for a missing test alone" and the re-seed residual line → G3.
- **C9** `contracts/stencils/loom/loom-block-plan-cards.md` refusal-card paragraph → forced by C5. Plan-Review judges cards against this block. Left unchanged, it would still tell the plan writer to name a test for every refusal, which the rewritten Reachability bullet no longer asks for.

**Per goal point:**
- **G1:** built by C1, C2 and C3. A grep of `pattern/` found no other pattern still asking for one test per case.
- **G2:** built by leaving the section alone. `git diff --stat` shows no change to `pattern/PATTERN-fabric-core.md`.
- **G3:** built by C4–C8, but only in part for `harden-rubric-review` (see F1).
- **G4:** built. `git diff --stat` shows only `.md` files.

No change lacks a trace, so I found no unrequested scope.

**Findings:**

**F1** — severity LOW, class `scope`, location `contracts/stencils/harden/harden-rubric-review.md:111-114`.
The hardener rubric gets the "never a finding by itself" half of G3, but not the half that lets a review ask to merge or drop narrow tests. The board entry asks for both halves in every one of the five named rubrics.
Evidence: the board entry's `## Goal` ("so a missing test for a single case is never BLOCKING, and a review may ask to merge or drop narrow tests"). By contrast, `loom-rubric-code-review.md:151-152`, `loom-rubric-plan-review.md:91-92` and `loom-rubric-discussion-review.md:64-66` each carry a merge or drop finding, and `burler-fix-check-rubric.md:12-13` (diff lines) accepts a merge or drop as no finding.
Fix: add one sentence to the "No finding for a missing test alone" bullet, saying a finding may ask to merge narrow tests into a broad one or drop a narrow test a broad one already catches.

Tool calls: none. The diff pieces, the board entry and the leftover greps already in context covered every trace.

Throwaway repositories created: none.
