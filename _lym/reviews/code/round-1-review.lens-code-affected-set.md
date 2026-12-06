```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the one changed rubric bullet forces outside its own lines.

**Per change, the set found, covered or not**

Change: the Loosened checks bullet of `contracts/stencils/loom/loom-rubric-code-review.md:95-104` now limits a fix to evidence the fixer can reach. It adds a MEDIUM `decision` deferral for a removal the answer key asks for.

- **Rubric consumers.** The Code-Bouncer and Code-Burler-Review rows interpolate the rubric as a marker value (header comment, lines 1-7). The added lines carry no `{{` and no new marker, so `contracts/stencils/rubric_test.go` (`TestLoomRubrics`) still holds. That test asserts no prose. Covered.
- **The Loosened-Check fragment** (`contracts/stencils/loom/loom-fragment-loosened-check.md`). Its trailer format, measured-cause rule and moved-assertion exemption are unchanged, and the new text contradicts none of them. Covered.
- **The Drift judge and driftengine way forward** (`contracts/stencils/drift/drift-template-judge.md:69-70`, `internal/driftengine/loosened.go:184-191`). Drift's way forward is a trailer, a revert or the dropped checks committed in a test. The new list carries the same three remedies and adds evidence a fixer can reach. No conflict. Covered.
- **The burler review format's rule on figures from another commit** (`contracts/stencils/burler/burler-review-format.md:54-57`). It already overlaps the new text and differs from it in places. See F1.
- **The fixer's handling of `decision`-class findings** (`contracts/stencils/burler/burler-step-fix.md:96-100`). The fixer leaves a `decision` finding for its parent to rule on. "Defer the finding to the run's parent" matches the wording the rubric already uses at lines 62 and 145. Covered.
- **Declared PATTERN changes.** My directive declares none, so there is nothing to land. Covered.
- **Commit messages and departures.** The range has no `Pattern-Departure:` trailer. The `Root-Cause:` trailer is touched by F1.
- **Stencil wording.** The bullet's existing rules are untouched (lines 91-94): the trailer requirement, the measured cause, the "flaky" exclusion and the moved-assertion exemption. Covered.

**Findings**

F1. Severity LOW, class `consistency`. Location: `contracts/stencils/loom/loom-rubric-code-review.md:99-104`.
- **What:** The added text restates a rule the burler review format already states, and its routing differs from that rule.
- **Evidence:** `burler-review-format.md:54-57` already says a `fix` never asks for a figure that only a build of another commit gives, "such as a measurement at the merge base". Such a finding is raised as class `decision`, and its `fix` names the figure, the commit it is taken at and why the target needs it, so the parent gets it.
- **How the two differ:**
  - The new bullet raises the `decision` finding only when the answer key asks for the removal.
  - It fixes the severity at MEDIUM.
  - It tells the fixer to leave the removal in place. It drops the review format's instruction that the `fix` name the figure and its commit.
  - When the answer key does not ask for the removal, the new bullet implies a non-`decision` fix: a revert or a moved check. The general rule says class `decision` instead.
- **Effect:** Reviewers get two overlapping rules that disagree on what the fix text carries.
- **Bearing on the commit message:** The Root-Cause trailer says the rubric bullet "let a finding's fix demand" base-run data. Yet a reviewer-wide rule already forbade that fix when the incident happened, so the trailer names only part of the defect.
- **Fix:** Have the new bullet defer to the format's rule rather than restate it. Keep only the part the format lacks: the removal is left in place when the answer key asks for it. Or line up the fix-text contents of the two rules.

Tool calls:
1. Read `contracts/stencils/rubric_test.go` and grepped the burler stencils for `decision`-class rules. My context lacked whether the test asserts rubric prose, and how the fixer and the review format treat `decision` findings.
2. Read `contracts/stencils/burler/burler-review-format.md:36-66` and its git log. Call 1 surfaced the format's rule on figures from another commit, and my context lacked its full text.

I created no throwaway repositories.
