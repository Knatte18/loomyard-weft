---
round: 3
focus:
  - "`Parks.Of` in `internal/boardengine/park.go`, with the parent's ruling that the task's record asks that no member of a parked project be released or run: does a front task under a parked project now stand under that park for the release check (`checkParkedReleases`), for `ListTasksBrief`, and for dobby's reading through `DobbyTasks` and `heldByEntry`?"
  - "The front-task filer releases its filed task through `board.SetStatus` (`internal/fronttask/fronttask.go` near line 210, `internal/fronttask/hub.go` near line 48): when the task's project is parked, what state is the task left in, what does each caller of the filer report, and does the message name a way forward?"
  - "Statements about how a front task relates to its project's park, in `internal/boardengine/doc.go` (`# Park`), `internal/dobbyengine/doc.go`, the doc comments and wanted values in `internal/boardengine/park_test.go` (`newParkBoard`, `TestParkGuards`, `TestListTasksBrief_CarriesPark`) and `_lym/landing/summary.md` under `## What changes`: do they match the code?"
---
