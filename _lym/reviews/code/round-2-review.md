---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: settledForSessionDown reads t.parked before the battenAlive branch and, for a parked run, counts only a registered RoleBatten record, so the dobby's own live record no longer refuses its CloseParked down. The tier2 test registers this process as RoleDobby under the hub owner over a running batten record and the down ends the session once the mark is committed. The fixer's refusal of an unparked live driver strand is sound, since a resumed LLM driver is a strand with no park marker.
  - id: F2
    status: resolved
    answer: noticeParkResumeCap reports a failed post and a failed record through the parkCapNotices EpisodeSet, which warns once per episode and logs later ticks at Debug, and settleParkedRuns ends the episode once no notice is owed.
  - id: F3
    status: resolved
    answer: A parked run reaches t.quiet, so a held Go-driver lock, a live loop or an unparked driver strand refuses the down. The sessiondown_test rows ParkedRunWithAHeldDriverLockRefuses, ParkedRunWithALiveLoopRefuses and ParkedRunWithAnUnparkedDriverStrandRefuses pin it.
  - id: F4
    status: resolved
    answer: The close guard goes through resuming(), which reads ChildDriverLockHeld, and the TestParkedRuns row on held driver locks covers the child's lock before the close goes.
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn reads DependencyPending off the board's current depends_on, NoSlot for the parked run with a pending dependency, and ChildDriverLockHeld for a parked run only, over a committed park mark.
  - id: F7
    status: resolved
    answer: TestParkedRuns gained rows for no close with a resume in flight or a cancel under way, the memory drop, no resume while the catch-up is owed or the run is owned elsewhere, the failed spawn and the retried post. TestSevereHalts_StallChase gained AParkedRunIsNeverChased.
  - id: F8
    status: resolved
    answer: The tier2 test now runs the down under a running batten record and a live dobby record, as the dobby's CloseParked meets them, and asserts the session ends once the mark is committed.
  - id: F9
    status: open
  - id: F10
    status: resolved
    answer: The down help in internal/reedcli/up.go names the parked case and its conditions, and internal/reedcli/doc.go matches.
  - id: F11
    status: resolved
    answer: resumeParkedRuns calls ResumePass first and only on success counts the resume, clears Closed, takes the slot and records the flight; the spawn-failure row pins it.
  - id: F12
    status: resolved
    answer: judgedParked reads CommittedParkMark first and calls ReadRun and runfsm.Judge only when the committed record holds a mark, so ReadRun's other reads never reach a run with no mark.
  - id: F13
    status: resolved
    answer: The NoSlot field doc names the parked run with a pending dependency, and startReady's doc names the parked runs the count leaves out.
  - id: F14
    status: resolved
    answer: The change description's blast radius reads runs.
findings:
  - id: F1
    carries: F5
    severity: MEDIUM
    class: decision
    location: internal/dobbyengine/parked.go#resumeParkedRuns
    summary: The board entry carries two orch corrections dated 2026-11-30, Hub cap and Paused parked runs, that the decision record lacks and the diff builds neither. HubSlots still counts a parked run, resumeParkedRuns checks no hub cap, and a pause-intent parked run reads Paused, so the dobby never resumes it.
    fix: Leave the code in place and defer this finding to the run's parent. Only the parent can rule whether the two board corrections bind this run, and that ruling is outside the fixer's write surface. The record takes no new entry once this review has begun, so the parent files a correction the record lacks as a board note for a new task.
  - id: F2
    carries: F9
    severity: MEDIUM
    class: scope
    location: internal/beamcli/dobbydeps.go#passArgs
    summary: The tier2 criterion that a resume reopens the session still has no test. The change description keeps it under To check by hand because spawnPass refuses to spawn under test, so the reopen rests on TestPassArgs alone.
    fix: "Add a tier2 test, `tiergate.Require(t, 2)`, that builds lym with `lymbin.BuildInto` and runs `lym batten run <slug> --resume-parked` through `lymbin.RunWithEnv` in the prime of a hubforge hub. Seed the pair as internal/loomcli/integration_parkedreeddown_test.go does: a batten seed and running status, and a committed park mark with no dependency pending on the board. Write the dobby state record naming the run as one the dobby drives, the record `dobbyengine.ReadState` reads for the flag's admission. Kill the pair's reed session on cleanup with `tmuxkit.KillOnCleanup`. Assert that the pair's reed session is live after the run, by `tmux has-session` on the pair's reed socket as that test does. Unverified: whether a hubforge fixture can carry the batten pass through Run-Shed to the inner `lym loom start` without a live agent engine, and which helper writes the dobby state record in a fixture; I read neither. If no fixture can, the other choice is to accept the gap, which only the parent can do by recording a `No test seam` entry for this criterion."
---

### [MEDIUM] The two 2026-11-30 board corrections are neither recorded nor built

**Location:** `internal/dobbyengine/parked.go#resumeParkedRuns`

**Issue:** Carried from round 1's F5, which the parent holds.
No added entry of the decision record settles it, so it stays open for the parent's ruling.

### [MEDIUM] No tier2 test of the resume reopening the session

**Location:** `internal/beamcli/dobbydeps.go#passArgs`

**Issue:** Carried from round 1's F9, which the parent ruled in scope.
The diff still has no test past `TestPassArgs` for the acceptance criterion "a resume reopens the session".
The change description's "To check by hand" section says so.

## Notes on the focus entries

- The dobby's own close of a parked run, with a live dobby record and batten reading running: it succeeds.
  The parked branch of `settledForSessionDown` checks only a registered `RoleBatten` record, then `t.quiet`.
  The dobby calls `CloseParked` only with no pass in flight and both driver locks free, so quiet passes, and `endOwned` spares `RoleDobby`.
  `TestIntegrationParkedReedDown_ClosesTheSessionOnlyOnceTheMarkIsCommitted` drives this path.
- A hand `lym reed down` between a resume and the committed clear: the resume pass is a registered batten, and the child's Go driver holds its driver lock for its whole life (`internal/loomcli/drivewiring.go`), so both refuse.
  One narrow gap remains below the incremental bar.
  `lym loom start` spawns `lym loom drive` detached and returns before the driver takes its lock, and the driver registers `RoleDriver` before it takes the lock.
  If batten exits inside that window, the parked branch sees no batten record and no held lock, and `endOwned` would end the starting driver.
  The run stays parked with nothing pending, so the dobby resumes it again, spending one resume of the cap.
- `settleParkedRuns` with a held child driver lock: `resuming()` reads `ChildDriverLockHeld`, which `DobbyRuns` reads for every parked run, so a resumed run whose dependency reads pending again is not closed while its child drives.
- `noticeParkResumeCap` log frequency: Warn once per episode through the `EpisodeSet`, Debug on later ticks, and Info on recovery, as PATTERN-child-processes asks.
  A record failure that repeats re-posts the notice on each tick; that sits below the incremental bar.
- A failed `ResumePass` spawn: it neither counts a resume nor clears `Closed`, takes no slot, owes no cap notice, and counts one failing pass through `passExited`.
  After `failingPassNoticeAfter` failures the failing-pass notice names `lym batten run <slug>` as its way forward, which a parked run refuses with D6's own way forward; it is no dead end.
- Test reach: `DobbyRuns`' three readings, each `parked.go` branch the focus names, the parked skip in `severeHalts` and the tier2 close are reached.
  The tier0 run of `internal/dobbyengine`, `internal/pairteardown` and `internal/beamcli` passed through `lym gate test`.
- The parked seam's read failures: `judgedParked` reads only the committed plan-ahead record until it finds a mark.
  A failure unrelated to the mark cannot fail the down of a run with none.
  A git failure reading that record still fails the down, as a read of the mark itself.

## Rejected

- `settleParkedRuns` calls `CloseParked` for a parked run with a pending dependency whatever `PairPresent` and `OwnedElsewhere` read.
  A run whose pair is not on this machine fails its close on every tick, logged once per episode.
  It sits below the incremental bar, so it is not raised.
