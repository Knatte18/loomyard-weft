---
round: 1
focus:
  - "contracts/stencils/burler/burler-step-fix.md, `Change description rule`: read the sentence on a `fix` key the validator refuses against the Dispute / fixed-differently / fix-as-proposed order above it. Does it leave dispute and deferral open for such a finding, and does its wording agree with the report's disposition values?"
  - "Same rule, shared by every burler fix round: can each fixer that may edit `_lym/landing/summary.md` act on it? Check the source-scope write surface and the never-run-git-on-`_lym` rule in internal/burlerengine/prompt.go and the step file, and whether `lym loom validate-description` runs under every recipe that uses this fix step (internal/loomcli arm and wiring)."
  - "contracts/stencils/loom/loom-rubric-code-review.md, the two added sentences: compare the stated Door and Blast radius format and the spec path with contracts/specs/loom-final-summary-spec.md, internal/summaryparser/description.go and the deployed specs layout. Does any wording refuse a form the validator accepts, or admit one it refuses?"
  - "_lym/landing/summary.md: check its claims against the diff and the recipes, in particular that every recipe's code-review fixer gets the fix-step rule and that plan and discussion fixers are unaffected."
---

Seed focus for round 1.
The range is a single commit that changes stencil prose in two files, so the questions are about how the new wording fits the rules around it and the validator it names.
