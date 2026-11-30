---
round: 2
focus:
  - "internal/dobbyengine/passes.go, triggerFor's Advanced expression, with TestRun_PassExitWakesTheLoop in internal/dobbyengine/loop_test.go: does a refused continue pass give a full pass and a failed pass wait for the probe tick on an exit-woken tick, and does a test fail when either arm is removed or inverted?"
  - "internal/dobbyengine/passes.go, collectExits and drivePasses, with the exitsRead field in internal/dobbyengine/loop.go: when listing runs, recording owed work or reading state fails after an exit was read, is the exit still planned later, and can a retained exit be applied to a later flight or planned twice?"
  - "internal/dobbyengine: the snapshot a flight records for a first pass, a resumed parked run (parked.go) and a move seen by history length alone; is each read correctly on the exit-woken tick, and covered by a test?"
  - "internal/dobbyengine/loop.go, awaitWake and nextWait: are a closed exit channel and the one-second floor before an exit-woken tick handled as documented and tested?"
  - "The commit messages of the review range and _lym/landing/summary.md: does a Root-Cause trailer name the defect the diff removes, and does every claim of improvement hold under the rubric's rule on figures?"
---
