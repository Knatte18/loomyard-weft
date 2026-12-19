```yaml
lens: guard-reach
outcome: reported
```

Guard-reach lens: tracing each guard, refusal and branch the cards add through its real entry point.

**Findings**

1. MEDIUM, card 3 (`3-drift-step-rules`), D2 "no change of behaviour": the card's fallback for a parent that cannot be read rests on a false claim and changes which backup is chosen.
   - The card has `nextFreeBackup` read the parent's names with one `os.ReadDir`. When the parent cannot be read, no names come back and `.1` is chosen. The card says the rename then fails "as it failed before, since the parent it renames in cannot be read".
   - This state can occur at that point. `backUpBaseline` only needs `baselineDir` itself to be readable (`internal/driftengine/capture.go:230`, `os.ReadDir(baselineDir)`), and a parent with write and execute but no read permission allows that.
   - Today `nextFreeBackup` checks each candidate with `os.Lstat` (`capture.go:264-275`), which needs only execute permission on the parent. So today it skips a `.1` or `.1.meta` that is taken.
   - `os.Rename` needs write and execute on the parent, not read. So after the change the rename does not fail: `.1` is chosen even when it is taken.
     - If `.1` is an empty directory, the rename replaces it.
     - If `.1` is missing but `.1.meta` is an empty directory, the metadata move at `capture.go:245` replaces `.1.meta`.
     - Either way the choice differs from today's.
   - Fix: keep the per-candidate existence check in the caller and pass the answers into `backupFacts`. Or, when `os.ReadDir` of the parent fails, fall back to today's `Lstat` loop or return the error.

2. LOW, card 9 (`9-farm-update-rules`), D2 bound "reads nothing it did not read before": a draining farm now reads the update record from disk.
   - `updater.begin` returns `drainRefusal` before it calls `readUpdateRecord(u.opts.InstallDir)` (`lymnet/farmserve/update.go:236-241`).
   - The card has `begin` read the facts under its lock and then call `updateBeginRefusal` once, with the record's refusal as one of the facts. So a draining farm now reads the record too.
   - This contradicts the overview's shared rule: "a caller that reads in steps calls it after each read with the facts read so far".
   - Fix: check the drain before reading the record, or fill the record's refusal only when the farm does not drain.

**Guards that reach their state** (no finding)
- Card 9: `judgeReport`'s branches match `connection.judgeAgain`'s switch (`connection.go:265-287`). `keptOffEnded` matches `closeOnceKeptOffEnds` (`connection.go:225-237`). The pending update with `blocked` true matches `update.go:243-253`.
- Card 10: the kept-off/unnamed, decode and stream-error refusals are in the order of `connection.beginProvision` (`connection.go:463-494`).
- Card 11: `floorPressure` and `cachePressure` follow `ramRoot.pressure` (`trim.go:116-140`). `weighRoot` and `busyAfterTrim` follow `scheduler.weigh` (`scheduler.go:453-492`).
- Card 12: `serveExitCode` covers both mode switches (`modes.go:350-359`, `modesownuser.go:74-90`). `probeExitCode` matches `runProbeMode`'s steps (`modes.go:368-390`).
- Card 23:
  - `ownHoldStep` matches the `ownHoldCovers` loop, with a parent of `""` mapped to the root at the caller (`internal/orchcli/watch.go:146-164`).
  - `remoteControlStrand` matches `launchRemoteControlName` (`remotecontrol.go:85-103`).
  - `noticeForHub` matches the two path comparisons (`pushnotifier.go:37`, `reconcilenotifier.go:37`).
  - `drivableEntry` matches the entry filter of `drivableLocation` (`pushnotifier.go:76`).
- Card 28:
  - `noteTriaged` matches the filter of `triageNotes` (`internal/beamcli/dobbytriage.go:84`). `filingRunInFlight` matches the released-state switch (`dobbytriage.go:262-267`).
  - `ownerArchiveSlug` matches `ownerarchive.go:68-75`. `landedPairReason` matches `landedpair.go:52-84`.
  - `leftoverRequest` is reached only for a landed, cancelled or halted-review pair, after the handed-over and orphan returns (`dobbydeps.go:744-765`).
  - `isTaskPair` matches `hubstop.go:204-217`. `statusWorktrees` matches `status.go:111-118`.
- Card 29: `parentUnmergedOf` keeps the stop at the first tip that is not held (`deps.go:486-501`). `pushBeamRefusal` matches `deps.go:421-423`.

**Tool calls**
1. Read `internal/orchcli` `pushnotifier.go`, `reconcilenotifier.go` and the start of `ownHoldCovers` in `watch.go`, which my context held only as spans the exploration report gave.
2. Read `lymnet/farmserve` `connection.go`'s judge and kept-off code, `scheduler.weigh` and `ramRoot.pressure`, to check the branches cards 9 and 11 extract.
3. Read `lymnet/farmserve` `runServeMode`, `runProbeMode`, `runOwnUserMode`, `runOwnUserEntered` and `beginProvision`, to check cards 10 and 12.
4. Read `internal/beamcli` `landedpair.go`, `tearDownLeftover`, `ownerArchiveBeforeRefusal` and `hubStopWorktrees`, to check card 28.
5. Read `internal/beamcli` `triageNotes`, `filingRunsInFlight`, `dobbyStatus` and the three `deps.go` seams, to check cards 28 and 29.
6. Read the rest of `ownHoldCovers`, `launchRemoteControlName` and `updater.begin`, to check cards 23 and 9.
