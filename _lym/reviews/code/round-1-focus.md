---
round: 1
focus:
  - "internal/boardengine/intake.go and internal/boardcli/intake.go: does intakeImport compare the vetted comment count against the fresh read's count on every vetted path, and is the refusal message naming the new comments as the way forward? Check off-by-one, missing-count and zero-count cases, and that an unvetted import is unchanged."
  - "internal/boardcli/intake_test.go, internal/boardengine/intakeguard_test.go, internal/beamcli/dobbyintake_realgithub_test.go: do the tests still check what they say, and is there a case for a count mismatch, a match, and a missing count in the payload?"
  - "contracts/orchrole/role-intake.md, autonomy-kind-intake.md stencil, plugins/ly/skills/board/SKILL.md, docs/overview.md, doc.go files: do they all describe the same payload field name and refusal behaviour as the code, and do they state the accepted gap (body and comment edits unseen)? Check stencil and comment-convention wording."
  - "Scope against the decision record: does the diff stay within binding vetting to the comment count, with no extra behaviour, and are all call sites that build or document the vetted import payload updated?"
---

Seed focus for round 1, derived from the decision record's Goal and the diff stat.
