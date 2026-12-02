---
round: 2
focus:
  - "internal/configreg/runsettings.go `refuseMovedAcross` and `PrepareRunSettings`: does a settings block holding an empty old area (`loom: {discussion: {}}`) or an empty retired module object (`tapestry: {}`) pass the read paths, given that a read must never refuse an old name?"
  - "internal/yamlengine/move.go `MoveBetween`: when the target file holds a scalar where the old leaf's new path needs a mapping, or an area where the old leaf is a scalar, does the reconcile report the outcome per leaf instead of failing the walk for the worktree?"
  - "Tests that exist at the review base in internal/configreg/runsettings_test.go (`TestProfilesCheckLoad`) and internal/battencli/runsettings_test.go (`TestPrepareRunSettings`): does every row the diff loosens from a refusal to a pass have a `Loosened-Check:` trailer with a measured cause on a commit of the range?"
---

Focus carries the open questions of round 1 as places to look, not as verdicts.
