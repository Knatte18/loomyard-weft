---
round: 2
focus:
  - "In `relaunchForReprompt` (internal/shuttleengine/relaunch.go), settle what happens when another process has already made the run record terminal (`recordStop` then `removeStrandIfPresent` in internal/shuttleengine/stop.go): whether the record write leaves it alone, whether the newly added strand is removed or left running, and what result the run returns, compared with `updateRelaunchRecord` and `endStoppedRelaunch`."
  - "Settle whether the preamble outcome in docs/research/bug-hunt-sessions.md and the bug-hunt-sessions `Outcome:` line in docs/research/README.md agree with each other and with the faults fixed at HEAD, including `shuttle-run-record-stale-save`."
---
