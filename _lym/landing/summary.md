# Draw the batten overview from the dobby's listing, judging no run twice

`batten overview` polled every 1 to 8 s, and each poll listed and judged every run the way the dobby does, then judged each run again for what it owes.
The listing also settled code tips and started pushers, so a display pane acted on runs, while `lym beam status` says it starts nothing yet builds the same view.
The profile in `docs/research/hub-services-cpu-profile.md` measured 10 to 12 % of a CPU for the overview under both loads.

This change makes the overview draw from what the dobby already read, and read without acting.

## What changes

- The dobby writes each run listing it reads to a new Listing record, `.lym/beam/listing.json` (`dobbyengine.ListingFileName`, `Geometry.ListingPath`).
  It writes only when the listing differs from the one last written, stamped with its PID and start ticks.
  A failed write is logged once per episode and holds nothing back.
- `DobbyViewReader.Read` draws a live dobby's runs from that record when its PID and start ticks match the process the dobby's state record names.
  It probes each run's driver lock again, so no run is read or judged again.
  For a dobby that is not live, or whose listing record is absent, undecodable or written by another process, it reads the runs from their files through a new `readDobbyRuns`.
  That read starts no pusher and settles no code tip, so the view acts on no run.
- `ViewRun` carries the owed push (`PushOwed`, `PushOwedError`) and the missing code tip (`CodeTipOwed`, `CodeTipMachine`) its verdict waits on.
  `DobbyRunCells` takes the overview's `Owes` cell from those fields through `runOwes`, which replaces the per-run `verdict` reader and its second `runfsm.Judge`.
- `DobbyRunsOf` now shares `dobbyRunViews` with the read-only path, which passes no acts.
  After the pusher start and code-tip settle, a run whose verdict waited on its code tip is judged again, so the listing's view carries the judgment from after the settle.
- `pattern/PATTERN-lym-files.md` lists `beam/listing.json` among the `.lym` caches.

## Design decisions

- The Listing record is a machine-local cache, never tracked, and the live dobby's next listing rewrites it.
  A record from an earlier process or another binary is ignored when its PID and start ticks do not match the state record's, which guards against a record a dead process left behind.
- The read-only path acts on no run, so opening an overview pane no longer pushes tips or starts pushers; the dobby's own listing still does both.
- Done runs are in the record; `BuildView` still drops them from the view as before.

## To check by hand

- The Listing record is tied to the live dobby only by the PID and start-ticks match against its state record.
  Check whether that holds across a dobby restart that reuses the PID, and whether the record should also be cleared when the dobby stops.
- The read-only fallback, `readDobbyRuns`, is meant to act on no run.
  A test pins that it starts no pusher, but none reaches `settleCodeTip` on that path, so the code-tip settle staying off is unpinned.
- Neither the CPU use of the overview nor the listing path was re-measured after the change; take a profile as in `docs/research/hub-services-cpu-profile.md` to confirm the drop.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine

Every worktree's dobby now writes `.lym/beam/listing.json`, and `ViewRun` gains four JSON fields.
The overview and `lym beam status` read through the changed view reader.
