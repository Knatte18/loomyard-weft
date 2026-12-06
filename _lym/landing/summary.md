# Inside an area, read no Claude usage records of other hubs

Starting a beam inside a closed area failed while reading Claude account usage:

```
claudeengine: read the usage record of account 1 in <other hub>/_bolt/.lym/claude: acquire read lock:
open <other hub>/_bolt/.lym/claude/usage/1.json.lock: permission denied
```

Beside the machine-wide usage records, the account pick reads the per-hub usage records an older build kept in each hub's Claude account directory, for their blocks and for a one-time first reading.
`recordedHubAccountDirs` in `internal/shuttleengine/claudeengine/machineusage.go` left out area hubs only outside an area.
Inside one it returned every hub the machine's hub record names.
Reading a record takes a read lock that opens a `.lock` file beside it, and the area grants no write on another hub's files.

## What changes

- Inside an area, `recordedHubAccountDirs` returns no directories and does not open the machine's hub record.
  The usage read then covers the machine-wide records and the told worktree's own account directory, which the area reaches.
- Whether the process runs inside an area is now taken from the engine's own area seam, the same one that places every account's config directory under the area.
  The area-hub filter, which only mattered outside an area, now applies whenever the hub record is read.
- Outside an area nothing changes.
- The package doc and the `accountUsage` doc say which hubs count inside an area.

## Design decisions

- The narrower of the two allowed fixes was taken: skip every other hub inside an area rather than read their records without a lock.
  A lock-free read would add a second read path for the same records and still read files outside the area's grants.
  The only loss is a block or first reading recorded in another hub's per-hub record by an older build, which the machine-wide record has carried since usage went machine-wide.

## Verification

`TestClaude_UsageIsMachineWide` gains `InsideAnAreaOnlyTheOwnHubsPerHubRecordIsRead`.
With the engine inside an area, it seeds a block in another recorded hub's per-hub record and one in the own hub's.
It asserts the other hub's block is not seen and the own hub's is.
On the old code the other hub's block is read, so the case fails there.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
