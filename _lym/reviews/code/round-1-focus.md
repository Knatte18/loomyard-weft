---
round: 1
focus:
  - "internal/runpusher/parentseams.go and internal/boardengine/store.go: does DoneWrite treat only a missing board entry as settled, while every other SetStatus error still surfaces as owed? Check the not-found detection cannot match an unrelated error."
  - "internal/runpusher/parent.go settleParent and settleOnOrigin: does a landing left unsettled still let pushParent run, without pushing a tip whose ancestors or sibling landings are unsettled in a way that breaks ordering or loses an owed done write?"
  - "internal/runpusher/parent.go and run.go: is a landing that origin already holds excluded from push candidates without being dropped before its done write settles, so no landing is left permanently owed or permanently skipped?"
  - "RecordLanding in internal/runpusher: does it record nothing only when origin holds the tip and the run's entry is done or gone, and still record a landing for a tip origin lacks or an entry not yet done? Check the lookup failure paths."
  - "internal/runpusher/run.go owed-retry logging: does the Warn fire only for repeated failures with the same cause, reset on success or a changed cause, and stay bounded in memory and log volume?"
  - "Tests in internal/runpusher/run_test.go and internal/loomcli/parentpush_integration_test.go: do they reproduce the pruned-entry scenario with literal expected values, cover each of the four Fix bullets, and avoid duplicating existing coverage?"
  - "The Root-Cause trailer on f497425f6: does it name the defect the diff removes, and does the decision record's Fix section (four bullets) match what the diff lands with no unlicensed extra change, such as the one-line change in internal/boardengine/board.go?"
---

Seed focus for round 1 over the committed range from the merge base.
