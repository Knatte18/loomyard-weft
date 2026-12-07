# Read process cgroups once per area-hub walk and per hub-records pass

Telling that a directory with no area on is no area hub reads `/proc/<n>/cgroup` for every process on the machine.
Callers that judge several directories or hubs at one moment repeated that scan for each.
The area-hub ancestor walk, a read or write of the hub records and the Slack relay's live-hub list now each share one reading.

## Cause

The outside-needs survey (`docs/research/area-outside-needs-survey.md`) counted about 3.3 million cgroup opens in one walk of a hub's life inside a closed area, over half of them by the creel daemon.
The loop behind them is the area-hub ancestor walk in `findAreaHub`, which judged a directory and each of its ancestors with a scan of its own.
This rests on the survey's committed tables and on the code, not on a raw trace:
inside the area, each absent area file went with about 550 cgroup opens, and the absent files were those of directories.
The tables name a reader only by executable, so the creel daemon's share is tied to this walk by the code alone.

Passes over the hub records had the same pattern, one scan for each listed hub with no area file.

## What changes

- `areaengine.AreaJudge` reads the processes at most once, and only when an area file and switch leave the answer open.
  It replaces `Proc.IsAreaHub`.
- The ancestor walk uses one judge for the whole walk.
- `hubregistry.Records.AreaOff` is now a factory of an `AreaCheck`, and each read or write of the records asks for one.
- `hubgeom.SlackGeometryOf` takes a judge, and the Slack relay shares one across its live hubs.
- `claudeengine` takes a live hub's area mark from the record instead of judging the hub again.
- The survey and the research index record its question 8 as acted on.

## Design decisions

- A judge's later answers stand on its first reading, so it is made for one pass and then dropped.
  Nothing is cached across passes.
- The bound is one scan per ancestor walk or records pass, not one per creel daemon operation.
  A cross-hub receive and each outbound attempt still make several records passes.

## To check by hand

- **No after count was taken.**
  The survey walk was not re-run, so the drop in cgroup opens is argued from the code and not measured.
- **The walk's loop** (`findAreaHub`, `internal/areacli/hub.go`): the diagnosis above is not confirmed by a trace.
  The records passes (`areaCheck`, `internal/hubregistry/hubregistry.go`) are not what the survey counted,
  since its registry listed only the one hub under test.
  The message of the first commit on the branch still blames them.
- **A creel daemon operation still scans several times** (`internal/creelcli/hubdirectory.go`):
  `Lookup`, `Geometry`, `RepositoryName` and `Startable` each open a pass of their own.
- **Per-hub scans remain** in the `hubs` verb of creel (`internal/creelcli/hubsverb.go`),
  and in `areaEntry`'s callers in `internal/machinecli` (`hubs.go`, `start.go`).
- **The claim of fewer reads has no before and after figures** (the survey's outcome lines and the research index).
  It is a statement about the code's structure.
- **Test coverage of one check per pass** (`internal/hubregistry/area_test.go`):
  `Live`, `Record` and `RecordArea` are pinned.
  The ancestor walk and the Slack relay's hub list have no test that fails if they go back to one judge per item.
- **The Slack relay's live-hub loop** (`liveHubGeometries`, `internal/slackcli/wiring.go`) now shares one judge.
  How often the relay runs it was not measured.
- **Integration tests** in `cmd/lym` and `internal/machinecli` changed for the new `AreaOff` signature; confirm they pass.

## Merge danger

**Door:** two-way
**Blast radius:** machine

A wrong area judgement reaches every hub on the machine through the hub records, the area guard and the Claude usage reads.
No record format changes.
