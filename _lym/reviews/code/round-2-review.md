---
verdict: APPROVED
findings:
  - id: F1
    carries: F6
    severity: MEDIUM
    class: design
    location: internal/beamcli/dobbydeps.go#runAutonomyStamps.readLevel
    summary: "The dobby tick still reads board.json once per run for each autonomy read. runAutonomyStamps.readLevel (dobbydeps.go:172) calls hubgeom.AutonomyWithRefusal, which builds its chain with hubgeom.TaskSettingChain, and that now reads the board on every call (hubgeom/autonomy.go:55, hubgeom/tasksetting.go:281). The tick calls it for every run in the Runs and RunsOf seams (dobbydeps.go:478-488) and again for every run through Severe.Level (dobbydeps.go:1090-1091, dobbyengine/severe.go:184) on a probe-due tick. So a tick reads the board up to 2N+2 times, against the one board read per tick the board entry takes from dobby-tick-judges-all-runs. Before this diff these reads went through ParentOf and read the origin record, not the board. The F6 fix moved only LandNotice and RunWatch.Level onto the tick's reading."
    fix: "In internal/hubgeom/autonomy.go add a variant of AutonomyWithRefusal that takes the board's entries, for example AutonomyWithRefusalFromBoard(location *lymcwd.Location, tasks []boardengine.Task, slug string), which builds its chain with TaskSettingChainFromBoard and otherwise behaves like AutonomyWithRefusal; have AutonomyWithRefusal read the board and call it. In internal/beamcli/dobbydeps.go give tickBoard a sync.Mutex so it is safe for concurrent use (runAutonomyStamps already locks for concurrent callers), and add a method that returns the tick's reading of the entries, read once when it holds none. Give runAutonomyStamps a way to read a run's level from that reading, and use it in the Runs and RunsOf seams and in severeDeps' Level, which all run inside a tick after TickStarts. Leave stamp's read as it is unless every stamp call is shown to run inside a tick: unverified whether the notice paths that call autonomy.stamp run only inside a tick. Extend TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick, or add a row beside it, so that Severe.Level within one tick keeps the reading after the board changes and reads the new value after TickStarts."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
    answer: The slug's row is dropped before top.Add (wire.go:1221-1225). The interrupted row of TestResolveWorktreeAccount_WritesOrRefusesTheRow stops the create between the add and the resolution, then creates again over the planted row and gets the row from the current value. That is the case the drop exists for, so the fixer's changed test row is accepted.
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: open
    answer: LandNotice and RunWatch.Level now share one reading per tick, but the tick's autonomy reads still build their chains through hubgeom.TaskSettingChain and read the board once per run, so the tick still reads the board more than once. Carried as F1.
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
    answer: A task taken over is now resolved afresh whether or not its pair was local. A local beam pair is left to its launch, which resolves a beam's value on every launch from that machine's own rows and registration. That meets the added entry 'A worktree's account is machine-local and resolved anew on takeover', so the fixer's narrower change is accepted.
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
---

### [MEDIUM] The dobby tick still reads the board once per run for autonomy

**Location:** internal/beamcli/dobbydeps.go#runAutonomyStamps.readLevel

**Issue:** This finding carries F6.
The F6 fix added `tickBoard` and `Deps.TickStarts`, and LandNotice and RunWatch.Level now build their chains from one board reading per tick.
The autonomy reads were left alone.
`runAutonomyStamps.readLevel` calls `hubgeom.AutonomyWithRefusal`, which calls `hubgeom.TaskSettingChain(prime, slug)`.
That function now calls `boardengine.ReadTasks` on every call.
The Runs and RunsOf seams call `autonomy.level` for every run they return.
`severeHalts` calls `Severe.Level`, which is `autonomy.readLevel`, for every run on a probe-due tick.
At the merge base these reads went through `ParentOf`, which reads the origin record and falls back to the board only for a slug with no record.
So the diff adds up to two board reads per run per tick.
The board entry takes dobby-tick-judges-all-runs' one board read per tick.

## Focus results

- Account row per worktree slug (battencli): on the fresh path, `dropAccountRow` runs right before `top.Add`.
  A refusal or crash at `refuseHeldMember`, `reconcileTaskPair` or the resolution itself leaves a complete pair with no row of the slug.
  The resume takes the keep-row branch, finds no row and resolves from the entry's current value.
  `ResolveWorktreeAccount(…, false)` also drops the row before it resolves.
  A pair left present but incomplete is refused with a cleanup remedy, and the next attempt takes the fresh path and drops the row.
  No resume can keep a row left by an earlier worktree of the slug.
  The interrupted row of `TestResolveWorktreeAccount_WritesOrRefusesTheRow` pins this.
- Adopt refusals: both sites name `fix what the refusal names, then re-run` with the hold's re-run.
  In takeOverRuns the re-run leads out: the run was not taken over, so it is still a moved run, and a task is resolved again.
  In the pair loop the re-run finds the pair local and skips the resolution.
  The adopt still leads out, and the beam's launch resolves and checks its account.
  A task moved with a local pair is resolved afresh; a local beam pair is left to its launch (see prior F11).
  `ARefusedAccountOfAnAddedPairEndsNamingTheRerun` reaches the pair-loop refusal.
  `ARefusedAccountOfAMovedRunStopsBeforeItsTakeover` reaches the takeover refusal.
- Dobby tick board reads: LandNotice and RunWatch.Level are called only from `landNotices` and `runWatch` inside `tick`, after `TickStarts`.
  They never use an earlier tick's reading.
  An empty reading comes only from an empty board, and a failed read holds none.
  The autonomy reads still read the board per run (F1).
- Listing cost: `listedAccountCells` writes nothing.
  `HeldAccount` reads the account file, and the Claude constructor behind `shuttleengines.AccountKeeper` does no I/O.
  See Rejected for the extra reads.
- README account shape: entry tables gain an Account column with the entry's own value, covering tasks, notes and done plain projects.
  An open plain project names its own account in its facts line.
  The Settings table shows the root's and each beam's value.
  `boardengine/doc.go` and `docs/reference/claude-accounts.md` describe this shape.

## Rejected

- `heldAccountOf` (internal/boardcli/accountlisting.go) builds its keeper through `hubgeom.EngineWorktree(pair)`.
  That function runs `IsPrime` and `pairIsBeam` for each listed task with a local worktree.
  For a task, `pairIsBeam` reads the origin record and then the whole board again, and `HeldAccount` reads the account file once per task.
  So `lym board list --text` reads the board once more per local task.
  The read needs only the worktree's name and the hub's account directory, as `dropWorktreeAccountRow` builds them.
  This is a cost with no wrong result, below BLOCKING.
  accountlisting.go is not in this round's changes, so the incremental rule allows no new finding.
- The context line in `docs/reference/claude-accounts.md` about each window being weighed in the pick describes windows, not the retired per-account weights.
  It is no breach of D12's "naming neither weights nor pins".
