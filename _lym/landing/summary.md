# Inside an area, read no Claude usage records of other hubs

`lym beam start` inside an area failed while preparing a run:
reading the usage record of an account in another hub's `.lym/claude` directory took a read lock,
and opening `usage/1.json.lock` there was refused with `permission denied`.
The area grants no write on another hub's files, and should not.

`claudeengine.(*Claude).recordedHubAccountDirs` now returns no hub directory when the session runs inside an area.
The usage read then covers only the machine-wide account directory and the told worktree's own account directory,
which `knownHubAccountDirs` already adds.
Outside an area nothing changes: the machine's hub record is read and every area hub in it is skipped.
No grant is added to the area contract.

## Design decisions

- Skipping the other hubs' directories was chosen over reading them without a lock file.
  It changes less, and it keeps the lock protocol the same for every reader of a usage record.
- The inside-area test is `areaConfigDir`, the check the engine already makes for its area handling,
  so the engine holds one notion of "inside an area".
  The `records.Inside` branch in the hub loop is gone, and the area-hub skip now applies unconditionally.
- Inside an area an account's per-hub block reads as the latest of the machine-wide block and the own hub's block only.
  A block another hub holds in its per-hub record no longer counts there.
  The one-time first read of the newest per-hub reading is likewise limited to the own hub.
- `doc.go` and the comments in `machineusage.go` state the inside-area rule.

## Tests

`TestClaude_UsageIsMachineWide` gains `InsideAnAreaOnlyTheOwnHubsPerHubRecordIsRead`.
It records a block for another hub and one for the own hub,
and checks that only the own hub's block reaches the result.

## To check by hand

Not run: `lym beam start` inside an area on a hub whose machine record names other hubs.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
