---
round: 1
focus:
  - "internal/shedengine/run.go routedInCause: does the entry it picks always explain the halt at hand? Check halts reached after a later non-Stuck visit, a goto, a resume or an earlier episode, and whether a stale cause can be named."
  - "internal/shedengine/run.go routed Stuck arm: check how the new HistoryEntry.Reason interacts with appendOrFold, recordedVerdict and every other reader or comparer of history entries."
  - "Does the issue's chain end to end carry the gate failure and its log: what Code-Burler-Fix puts in OutputPointer.Reason, then the step log, step envelope, status error and halt note? Also check the other routed-Stuck arms (reroute.go) and the paused-while-routing case against the Reason doc comments."
  - "StepResult.Reason is now non-empty on a running routed Stuck: does any consumer treat a non-empty reason as a halt or pause?"
  - "Check the Merge danger call (door and blast radius) and the change description's claims against the diff, including the new use of the persisted history reason field and the changed bouncer reason text."
---
