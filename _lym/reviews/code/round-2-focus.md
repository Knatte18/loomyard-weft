---
round: 2
focus:
  - "internal/hubgeom/parentof.go and internal/battencli/dobbyreads.go DobbyParents.Of: does a pair's parent reach the dobby's owner readers through hubgeom.ParentOf as the one exported resolver, as PATTERN-owner-machine requires, and does DobbyParents keep a parent for good only when the origin record existed before the parent read, caching a record that appears between the reads only as board-decided?"
  - "internal/beamcli/dobbydeps.go TickStarts and its tests: does any test fail if TickStarts stops calling the parents cache's ForgetBoardAnswers, so that a task moved under a beam keeps the prime as its parent?"
  - "internal/dobbyengine/starts.go firstPassExited: is a first pass that exits PassExitDriverLive (82) before a live batten driver wrote the run's status file treated as no refused start, with no backoff and no orch notice, and does a test pin it?"
  - "docs/overview.md, the dobby paragraph on [run watch] stop lines: does it say a batten stop is told only once the live batten driver lets go of the run, unless a pause or cancel covers it, and does that match driverSettles in internal/dobbyengine/runwatch.go?"
---

Each entry names a site round 1 found wanting; the branch has changed it since, unreviewed.
