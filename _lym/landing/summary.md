# Read every process's cgroup once per pass over the hub records

The closed-area survey (`docs/research/area-outside-needs-survey.md`) traced 3.28 million opens of `/proc/<n>/cgroup` in one walk, the creel daemon over half of them, and many ended in `ENOENT`: whole-machine scans racing exiting processes.

## Cause

To tell that a hub with no area on is no area hub, `areaengine.Proc.IsAreaHub` falls through to `ScopeHoldsProcess`, which reads the cgroup file of every process on the machine.
`hubregistry` judged each listed hub with a call of its own, so one pass over the area registry or the machine record scanned `/proc` once per hub whose area file is absent.
The creel daemon makes such a pass on every `Lookup`, `Find`, `Live` and record write, and the registry the survey ran against carried many stale entries for hubs with no area file.
The area-hub ancestor walk in `areacli` (`findAreaHub`) did the same, scanning once per ancestor directory.

## Change

- `areaengine` gains `AreaJudge`, from `Proc.NewAreaJudge`.
  It answers `IsAreaHub` the same way. For all the hubs it judges, it reads the processes at most once, and only when some hub's area file and switch leave the answer open.
  `Proc.IsAreaHub` is now a judge used once. It moves from `file.go` to `inside.go`, beside the scans.
  The `/proc` iteration is shared by `processesIn` and the new `heldScopes` through `eachScope`.
- `hubregistry.Records.AreaOff` becomes `func() AreaCheck`. Each read or write of the records asks for one check, so one pass costs at most one scan.
  `Live` shares one check between the area registry and the machine record.
- `areacli.findAreaHub` uses one judge for the whole ancestor walk.
- `claudeengine.recordedHubAccountDirs` takes a live hub's `Area` mark from `Live` instead of judging each hub again.
  Outside an area, `Live` lists only area-registry entries, marked `Area`, and hubs it has already judged to be no area hub, so the answer is the same.
- The survey's preamble and index entry record that question 8 is acted on.

## Design decisions

- One judge serves one pass and is then dropped. It holds no reading across passes.
  That keeps the guard that a hub stays an area hub while a process of its area lives, whose file was removed or whose switch was turned off, as current as each pass.
- No time-based cache was added, and stale registry entries are not pruned on read.
  Inside an area the registry is read-only, and a cache would delay the end of an area.
- No before/after counts of the reads were taken.
  The change is structural: N scans per pass become at most one.

## Tests

`TestProcScopeHoldsProcess`'s new `AreaJudge_JudgesEveryHubByOneReadingOfTheProcesses` row shows that a judge answers from its one reading:
a process that joins a hub's scope after that reading is not seen by the judge, while a fresh judge sees it.
The existing `IsAreaHub`, `TestAreaOff` and records tests cover the unchanged answers. Their stubs now return a check per pass.

## Merge danger

**Door:** two-way
**Blast radius:** creel

The change touches only in-process judgement; no record format moves.
If it is wrong, a hub is judged an area hub, or not, wrongly, which would misroute creel mail across hubs or the area guard's refusals.
`docs/research/area-outside-needs-survey.md` and `docs/research/README.md` are also edited by a concurrent change to the same survey, so their outcome lines may conflict at merge.
