---
round: 2
focus:
  - "internal/reportengine/timingwaits.go, readBatchWaits: where does a batch_waiting wait open and close for each of Webster's and Weaver's state files? Check every code path that commits either file between a batch going waiting and its resumed attempt ending, including internal/weaverengine/run.go's re-entry save, record.go, resume.go and verify.go's CommitRecords, and whether any active implementer time can be counted as waiting or any waiting time lost."
  - "internal/reportengine/timingwaits.go, readBatchWaits: are all waits recorded by earlier commits of the run found when the tip lacks a state file, as after a rework archives Webster's run directory (internal/loomcli/runrecords.go) and a later generation runs Weaver? Is the history walk still bounded to the run?"
  - "Any code that reads another module's committed state from reportengine: does it decode through that module's own parser, so reportengine declares no part of the format?"
  - "Webster's state path: is websterengine.StateRel the one source of it, with no second derivation left, for instance in internal/weaverengine/active.go?"
  - "_lym/landing/summary.md: do its claims, its Design decisions bullets and its Merge danger blast radius match what the diff can change, including dobby's row-overrun stall bound (internal/dobbyengine/runstall.go overrunBound, fed through internal/beamcli/dobbydeps.go from reportengine.ComputeTiming and reportengine.RowPhase)?"
  - "internal/reportengine/timing.go and timingspans.go: do the phase constants' comments agree with the rows each phase table maps to them, hardener rows included?"
---
