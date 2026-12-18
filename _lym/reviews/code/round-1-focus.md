---
round: 1
focus:
  - "internal/planparser/targetdirs.go CardPackages: the disk check reads the worktree as it is at gate time. Settle what an extensionless file target that is not on disk then maps to (a Rename's old side, a Move source, a Delete beside other targets, a file another card removed), against the card rename case the decision record reports."
  - "internal/planparser/targetdirs.go CardPackages: removedFrom and writtenTo are filled from targetDir, while the loop now looks them up by the remapped dir. Settle whether the removed-package drop still holds when extensionless files are among a card's removals or writes."
  - "Callers of CardTargetDirs and targetDir outside CardPackages (internal/planparser/verifypackage.go, internal/batcher/dag.go, internal/batcher/estimate.go): settle whether any of them also treats an extensionless file as a directory or Go package in a way the decision record's goal covers."
  - "internal/planparser/cardpackages_test.go new case: settle whether it exercises what the change claims, including the nested-module path, the not-named-Go rule, and the file shapes the decision record reports (a rename of extensionless data files and probes)."
---

Seed focus only. No round has been judged, and none of these entries states a verdict.
