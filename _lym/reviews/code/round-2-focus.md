---
round: 2
focus:
  - "In internal/shuttleengine, list every way a tented session ends or has its run record overwritten (relaunchUnderAccount in accountrelaunch.go, relaunchForReprompt in relaunch.go, every return of finalize in wait.go including gate and fork-audit errors, stopRecorded) and settle whether the shared account links are checked, put back and reported for the old session on each, before its Tented and GuardedLinks values are replaced."
  - "Where finalize in internal/shuttleengine/wait.go leaves a strand alive (KeepPane, a kept pane on a non-Done outcome, a failed RemoveStrand), settle whether the link repair runs at a time when the tented session can no longer change the links, and whether anything checks them when that session later ends."
  - "Follow every caller of StopStrand and of the runner's removal paths (strand broker end, reedcli, orchcli, dobby, beamcli, loomcli, battencli, burlercli, webstercli) and settle whether a repaired link reaches both the session log and a creel mail to the orch on each, and whether any new wiring respects the package import boundaries."
  - "For opened sessions (internal/shuttleengine/open.go, OpenLaunch and the openRecord) and revived strands (the revival block in internal/shuttleengine/tenter.go), settle whether the links are checked before each tented start and after each tented session, and whether the change description says what the code does."
  - "In accountGuardedLinks and accountGuardedPaths (internal/shuttleengine/claudeengine), settle what a tented start does when the account holds a file or directory of its own where a shared link belongs, CLAUDE.md included, and whether an untented launch can fail because of a read error on a shared entry."
---

The findings cluster on paths where a tented session ends without its links being checked, so round 2 should trace those paths as a set.
