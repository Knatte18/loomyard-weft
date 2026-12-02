---
round: 2
focus:
  - "Definition of critical in `pattern/PATTERN-test-speed.md`, `contracts/stencils/loom/loom-rubric-code-review.md`, `contracts/stencils/loom/loom-rubric-plan-review.md`, `contracts/stencils/loom/loom-rubric-discussion-review.md`, `contracts/stencils/burler/burler-fix-check-rubric.md` and `contracts/specs/refusal-spec.md`: does every file give one list of what makes a case critical, and does no clause in that list hold for every refusal or guard, so that a refusal needs its own test only when it broke before or guards something critical?"
  - "Severity of a missing-test finding in the same six files and `contracts/stencils/harden/harden-rubric-review.md`: can a reviewer following any rubric raise a BLOCKING finding for a missing test of a single case or an unreached refusal, which `pattern/PATTERN-test-speed.md` and `contracts/specs/refusal-spec.md` say is never blocking?"
  - "Reachability bullet in `contracts/stencils/loom/loom-rubric-plan-review.md`: does a card whose named input an upstream check rejects still read as a finding that names that upstream check, as it did before the diff, and does the sentence that a card naming no test reaching the refusal is no finding leave that rule intact?"
  - "Merge-or-drop permission: do the five rubrics the change names, among them `contracts/stencils/harden/harden-rubric-review.md`, each let a review ask to merge narrow tests into one broad test or to drop a narrow test a broad one already catches?"
  - "Sentences left unchanged next to the edits in `pattern/PATTERN-test-speed.md` (the redundant-test bullet) and `contracts/stencils/loom/loom-block-plan-cards.md` (the raw I/O error sentence): does each still say what it means after the neighbouring sentences changed?"
---

This focus file lists places where the first round's wording conflicted; the reviewer judges them from the text as it stands.
