---
round: 1
focus:
  - "internal/fabriccli/clone.go CloneAndWire against internal/hubreconcile/walk.go reconcileHubWide: trace what the board holds when holdsNoModuleConfig runs during a real `lym fabric clone`, given the ReconcileHubWideAt and ReconcileAll calls and the board commit ahead of hubreconcile.Ensure, and settle whether the reported case (two repositories with no lym state) reaches the first-write branch and whether the commit's Root-Cause line describes that path."
  - "internal/hubreconcile/ensure_integration_test.go TestEnsure_FirstConfigWriteMarksEveryReinterpretationAndMailsNothing: the fixture builds its new hub by removing the board's config directory; settle whether that state matches what the clone path hands the walk, whether the test would catch the reported warnings coming back through `lym fabric clone`, and whether it fails without the production change."
  - "internal/hubreconcile/reinterpret.go holdsNoModuleConfig and the firstWrite case: settle whether `no module config file on the board after the prime fold` identifies exactly the hubs with no earlier value, including an older or partly wired hub whose values sit in pair worktrees' own files, local layers or board entries that RunsWithoutFile changes read, a clone that joins an existing hub, and a retry after a walk or clone that failed part way."
  - "internal/hubreconcile walkHub on a new hub: settle whether any other notice path (per-machine carries, template-followed lines, fold and account-letter lines, moved keys) still logs or mails on a first config write, against the decision record's requirement that such a hub says nothing."
  - "internal/hubreconcile/doc.go, the reconcileHubWide and applyReinterpretations comments and pattern/PATTERN-config-layers.md: settle whether their statements about when a hub takes its first config write agree with the code and with each other, and follow the comment and wording conventions."
---

The decision record holds only its Goal, so the Goal is the answer key for scope.
The diff is one commit touching `internal/hubreconcile` and one PATTERN file.
