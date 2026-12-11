---
round: 2
focus:
  - "Patterns in internal/boardengine/outsidesteps.go (otherHubPattern and the clone and config step patterns): settle whether a task body that names a hub by its shortname or as 'the hub' (e.g. 'File one task on the ts hub and start its run', 'Configure the hub's gate.yaml', 'Run lym config set gate.scoper typescript on the hub') or makes a hub without a form of 'clone' (e.g. 'Set up a hub called ts from the repo lym-typescript') now warns with the right steps, and whether TestStepsWarningNamesTheStepsATaskBodyAsksOfItsRun in outsidesteps_test.go pins those wordings."
  - "Warning text at internal/boardengine/outsidesteps.go (the format string of outsideRunStepsWarning) and the doc comments of outsideRunStepsWarning, UpsertResult.StepsWarning and UpsertTaskReporting (siblings.go), PromoteResult.StepsWarning and PromoteTo (board.go), plus the upsert and promote help in internal/boardcli/cli.go: settle whether the wording claims only what a word match can show (that the body names a step, not that it asks its run for it), since on this hub's board 6 of 29 entries match and only describe a step."
  - "Write paths that file a task or change a task body: UpsertTasksBatch and MergeTasks (internal/boardengine/board.go), UpsertTaskWithRecord (internal/boardengine/recordupsert.go), applyWrite and promote (internal/boardserve/write.go) and fileRaddleEntry (internal/boardengine/raddlefile.go): settle whether each either warns the way upsert and promote do or is named as silent in the change description (_lym/landing/summary.md), with no unlisted silent path."
---

The first two entries cover the gating design findings, missed wordings and the over-claiming warning text.
The third covers the open MEDIUM scope finding on silent write paths, whose fix changes several return contracts.
