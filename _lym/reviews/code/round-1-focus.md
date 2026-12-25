---
round: 1
focus:
  - "contracts/stencils/engine/claude/edit-directive.md, the added sentence: does following it avoid the fault the record reports in each Edit shape, including a replacement that deletes text, one that ends at the end of a line or of the file, and one where no token follows the space? Is its wording clear and true to what the record reports about old_string and new_string?"
  - "internal/editdirective/doc.go and pattern/PATTERN-stencil-ownership.md: does the new engine-specific exception agree with the neighbouring statements that each copy carries every rule, in both files and anywhere else in the repository that states that invariant, including tests that compare the two engine copies?"
  - "Placement of the rule: is the Claude copy alone the right home, judged against contracts/stencils/engine/codex/edit-directive.md and any other stencil or instruction text that tells a Claude agent how to use Edit?"
---

Seed focus for a three-line, single-commit diff with a decision record and no plan.
The record's goal asks to consider one line in the file-editing directive, so the questions above cover
that line, the invariant wording changed alongside it, and where the line lives.
