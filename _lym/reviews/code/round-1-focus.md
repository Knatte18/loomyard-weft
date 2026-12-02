---
round: 1
focus:
  - "Rubric coverage: the board entry names `loom-rubric-code-review`, `loom-rubric-plan-review`, `loom-rubric-discussion-review`, `burler-fix-check-rubric` and `harden-rubric-review`; settle whether each one's wording, as the diff leaves it, never makes a missing test for a single case BLOCKING and lets a review ask to merge or drop narrow tests."
  - "Pattern coverage: settle whether `PATTERN-refusal-way-forward`, `PATTERN-test-speed` and `PATTERN.md`'s index lines say one broad test reaches many behaviours and refusals, with no rule asking a test per refusal, branch or key; and whether `PATTERN-fabric-core`'s Tests section is left untouched, as the entry requires."
  - "Leftover per-case test asks: search `contracts/` (stencils, specs, orchrole) and `pattern/` for remaining wording that still asks a test per refusal, branch or key or a reaching test for every refusal, for example in `contracts/stencils/darn`, `contracts/stencils/drift` and `contracts/orchrole`; settle which sit inside the entry's scope and contradict the new rule."
  - "Internal consistency: settle whether `refusal-spec.md`, `PATTERN-refusal-way-forward.md`, `loom-block-plan-cards.md` and the Plan-Review reachability bullet agree on what a refusal needs (a named input always, a named test only for a case that broke before or guards something critical) and on the exemptions for raw I/O errors and fail-loud wiring guards."
  - "Scope: the entry says text only, no Go code, and names a fixed list of patterns and rubrics; settle whether the diff touches anything outside that list (the `loom-block-plan-cards.md` and `refusal-spec.md` edits in particular) and whether it is licensed by the entry."
  - "Stencil wording: for each changed stencil, settle whether a rule the entry did not ask to change was dropped, weakened or contradicted, notably the `Test economy` redundancy findings and the harden rubric's record-every-finding rule."
  - "Tooling names and wording: settle whether any added line names the tooling that wrote the change in a repository document, and whether the new text states the 'broke before or guards something critical' test with the same definition of critical in every file."
---

Seed focus for round 1. The change is text only: patterns, a spec and stencils.
Mechanical gates cover stencil and pattern format, so the questions above are about meaning, scope and leftovers.
