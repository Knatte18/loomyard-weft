# Draw the overview's runs from the dobby's listing, and act on no run

The overview pane (`lym batten overview`) and `lym beam status` built a dobby's view through `DobbyViewReader.Read`.
That call listed every run with `DobbyRuns`, which reads and judges each run the way a dobby tick does.
It also starts the pair's pusher (`runpusher.StartIfAhead`) and settles the run's code tip, so a display pane acted on runs.
`lym beam status`, whose help says it starts nothing, did the same.
The pane then judged every run a second time (`DobbyRunCells.Of` through `pairteardown.ReadRun`) only to word what the run owes.
It did all of this on every poll, every 1 to 8 seconds.

## What changes

- **The dobby records its listing.**
  After each listing in its pass step, the dobby writes the runs it read, done runs included and each with the verdict it judged, to `listing.json` in the worktree's `.lym/beam/` directory (`dobbyengine.Listing`, `Geometry.ListingPath`).
  It writes only when the listing differs from the one it last wrote.
  A failed write is logged once per episode and holds nothing back.
- **The reader draws a live dobby's runs from that record.**
  `DobbyViewReader.Read` takes a live dobby's runs from the record and probes each run's driver lock again, so the pass cell stays current.
  For a dobby that is not live, or one that has recorded no listing yet, it reads the runs from their files through `readDobbyRuns`.
  That read starts no pusher and settles no code tip.
  `DobbyRuns` and `DobbyRunsOf` keep acting for the dobby's own wiring and the owner archive, and both share one body (`dobbyRunViews`) with the read-only path.
- **What a run owes comes from the view.**
  `ViewRun` gains `push_owed`, `push_owed_error`, `code_tip_owed` and `code_tip_machine`, which `BuildView` fills from the run's verdict.
  `DobbyRunCells` words the Owes cell from them and no longer judges any run, so its verdict seam is gone.
  The new fields also show in `lym beam status`'s JSON.

## Design decisions

- A live dobby's runs in the view are as the dobby last read them.
  The dobby reads a run again when its status files change, when its pass exits and on every probe tick, so a change the file watch does not see reaches the view at the next probe tick, as it reaches the dobby's scheduling.
  While the dobby holds its scheduling, such as during a catch-up from origin, the record keeps its last listing.
- The driver lock is the one fact the reader reads again for each listed run.
  A pass the dobby spawns takes that lock before its first status write, so without the probe the pass cell would lag the pass.
- The other reads of a poll stay as they were: the released tasks, the hub's runs in flight for `beam.hub_max_runs`, and the hub's orchs.
  They read files and judge no run, and they start nothing.

## Tests

- `TestDrivePasses_RecordsTheListingItRead` pins that a tick writes the runs it listed and rewrites the record when they change.
- A `TestBuildView` row pins that a view run carries the owed push or code tip its verdict waits on, and nothing for any other wait.
- `TestDobbyViewReader_DrawsALiveDobbysRunsFromItsListing` pins over a real hub that a dobby that is not live has its runs read from the run files, and a live one has them drawn from its record.
- `TestDobbyRunCells_ReadsTheRunsFromDisk` now takes the Owes cell from the view runs.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
