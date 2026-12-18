---
round: 1
focus:
  - "internal/boardengine/arrasrelease.go: does isBugOrEnhancement (and the MotifReason == \"\" test) match exactly the condition under which the motif rule refuses a bare motif upsert? Compare with the motif rule's own predicate and with `lym board entry-types`, including a task whose type is unset or defaulted."
  - "internal/boardengine/arrasrelease.go: the darn route and the motif-with-reason route in the refusal text; are the JSON keys, recipe constants and MotifReasonKey correct, and would each suggested upsert actually pass the board's checks (e.g. darn on a bug or light enhancement)?"
  - "internal/boardengine/arrasrelease_test.go: do the changed and new tests cover both branches (bug/enhancement without reason, with reason, other types) and assert the named commands, and do the old assertions still check what they say?"
  - "internal/boardengine/arrasrelease.go and doc.go: do the function comment and the package doc paragraph agree with the code's behaviour, and do they follow the repository's comment conventions (one sentence per line, no stale wording)?"
  - "Scope against the Goal in the decision record: is a task with a MotifReason already set, or any non-bug/enhancement type, left with the unchanged motif-only hint?"
---

Seed focus for round 1. The change is small and confined to boardengine; the main risks are predicate drift from the motif rule and test coverage of both branches.
