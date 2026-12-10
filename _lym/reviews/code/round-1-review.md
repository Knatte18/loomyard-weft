---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/battencli/cli.go#ensureParentDobby
    summary: lym batten run and a hand pass bring up the dobby of the run's parent, which for a member of a root-driven beam is the beam itself; it runs no dobby, its bring-up is refused as root-driven, and the driving dobby is never checked or started
    fix: "In internal/battencli/cli.go ensureParentDobby, keep `parent` from parentWorktree for the owner check and the landing-hold check, and resolve a second name, `driver`, for liveness and start: call hubgeom.DriverOf(prime, slug), which is exported and already imported by battencli, and map an empty answer to prime.WorktreeName. Pass `driver` to hubgeom.DobbyGeometry, to live and to start, and build startWay from `driver`, naming `lym beam start root` when driver is the prime's name. Add a row to the existing ensureParentDobby test, if one exists, with a task whose parent is a root-driven beam, asserting that start is called with the prime's name. That such a test exists is unverified."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/battencli/wire.go:829
    summary: dobbyReading reads the dobby state of the run's ParentOf worktree, so a pass under a root-driven beam reads as undriven, marks its own pid and misses the driving dobby's recorded sleeps
    fix: In internal/battencli/wire.go dobbyReading, replace hubgeom.ParentOf(prime, slug) with hubgeom.DriverOf(prime, slug). Keep the mapping of an empty answer to prime.WorktreeName and the rest of the function as it is.
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/orchcli/rolerequests.go:93
    summary: releasedRunSettings gathers an orch's request-mail pointers from tasks whose parent is that orch's worktree, so the runs under a root-driven beam, which now post to the driving orch, are left out of the driving orch's prompt
    fix: "In internal/orchcli/rolerequests.go, build parentOf at line 93 over hubgeom.DriverOf instead of hubgeom.ParentOf. In releasedRunSettings, replace boardengine.ParentBeam(tasks, task.Slug) with boardengine.DrivingBeam(tasks, task.Slug), so a task with no status resolves through the board the same way. Update the releasedRunSettings doc comment from \"parent beam\" to the beam or prime whose orch drives the task."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/boardengine/owners.go#AdoptSubject
    summary: AdoptSubject names a root-driven beam as the subject that moves a task under it, so every owned-elsewhere refusal built on it tells the operator to run `lym adopt <beam>`, which turns the beam self-driven instead of moving it with root
    fix: "In internal/boardengine/owners.go Owners.AdoptSubject, return slug itself only for a beam project that is not an open root-driven beam: change the condition `!held || entry.isBeamProject()` to `!held || (entry.isBeamProject() && !(entry.RootDriven && !entry.Done))`, so an open root-driven beam and everything under it resolve to the self-driven beam above or to RootSubject. Update its doc comment to say so. Callers needing no change were read at internal/orchcli/watch.go:140-170, whose walk already passes ownerless beams. Add one row to the existing AdoptSubject test, if one exists, for a task under a root-driven beam under the prime, expecting RootSubject. That such a test exists is unverified."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/pawlwiring.go:136
    summary: For a root-driven beam, Beam-Await's StopDobby and StartDobby are no-ops while DobbyLive reads the driving dobby, so a driver seen down is never restarted, and the landing re-check does not stop the dobby that starts the beam's members
    fix: "In internal/loomcli/pawlwiring.go, have StartDobby bring up landingDobbyWorktree(hub, slug) through orchcli.BeamUpWorktree instead of returning early for a root-driven beam. Keep StopDobby a no-op for a root-driven beam, since stopping the driver would stop the prime's work across the hub, and state in a comment above the Steps block that the ready flag's fork refusal (internal/battencli/beamfork.go:97-102) keeps members out during the re-check. Whether BeamUpWorktree on an already-live prime dobby is a harmless no-op is unverified."
  - id: F6
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/pawlengine/beamawait.go:266
    summary: Beam-Await's dobby-down notice for a root-driven beam names `lym beam start <beam>`, a command the diff now refuses for such a beam; the change description lists this as a gap left for later, and no ruling accepts it
    fix: "Make the notice at internal/pawlengine/beamawait.go:266, and the other `lym beam start` notices at :225 and :486, name the worktree whose dobby DobbyLive reads. Add a pawlengine.Deps seam, or a field that loomcli fills from landingDobbyWorktree in internal/loomcli/pawlwiring.go, and name `lym beam start root` when that worktree is the prime. The exact Deps shape is unverified: the pawlengine.Deps definition was not read."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/dobbyengine/describe.go:295
    summary: The describer step that rewrites a beam's change description after member landings runs only for the dobby's own beam, so a root-driven beam, the new default, never has its change description rewritten; the change description lists this as a gap, and no ruling accepts it
    fix: "In internal/dobbyengine, run the describer step for each beam Deps.DrivenBeams lists, the way landBeams in land.go runs the landing step for them, keying any per-beam state by slug. The describer's current state fields and seams were not read, so how its per-beam state is keyed is unverified."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/adoptcli/foreground.go:78
    summary: The first movedRuns call of `lym adopt <root-driven beam>` runs on the owners read before the write, where the beam is still root-driven, so its member runs are left out of refuseStandingMove's check
    fix: "In internal/adoptcli/foreground.go, build the list that is passed to refuseStandingMove from owners in which each named slug's RootDriven mark is cleared: copy owners.Entries, set RootDriven false on each slug in slugs, and pass that copy to movedRuns. That makes movingParent stop at the adopted beam. The takeOverRuns call after the write stays unchanged."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/ownerplan.go:190
    summary: settleOwnerWrite records a root-driven beam only when its effective owner equals req.Machine as a string, so a prime owner recorded under a former name of this machine makes `lym beam create` report its owner write lost
    fix: "In internal/boardengine/ownerplan.go settleOwnerWrite, for the claim and root-driven case, judge the standing owner through the registry: count the slug as recorded when `!OwnedElsewhere(effective, owners.Registry, req.Identity)`, falling back to machinename.Identity{Name: req.Machine} when req.Identity.Name is empty, as planOwnerWrite does. Otherwise add it to lost as now."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/adoptcli/cli.go:86
    summary: The --all flag help and the adoptcli package doc still say --all adopts every open beam, but it now skips root-driven beams
    fix: "In internal/adoptcli/cli.go:86, change the flag help to \"adopt root and every open self-driven beam project\". In internal/adoptcli/doc.go:14, say that --all names every self-driven beam not done, and that a root-driven beam moves with root."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:959
    summary: The overview still says `lym beam start --all` starts the prime and every beam this machine owns; root-driven beams are now left out
    fix: In docs/overview.md:959, say it starts the prime and every self-driven beam this machine owns.
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/runlock.go:144
    summary: The project-record lock refusal tells the operator to run `lym loom decision add` from the beam's own orch, which a root-driven beam does not have
    fix: In internal/boardengine/runlock.go ProjectRecordLockedError.Error, replace "from the beam's own orch" with "from the orch that drives the beam".
---

### [BLOCKING] `lym batten run` brings up a root-driven beam's dobby instead of the driving one

**Location:** internal/battencli/cli.go#ensureParentDobby

**Issue:** `parentWorktree` resolves through `hubgeom.ParentOf` (cli.go:707), and for a member of a root-driven beam that parent is the beam.
`live` reads false, since the beam runs no dobby, so `start` calls `orchcli.BeamUpWorktree(beam)` (cli.go:791).
The diff makes `beamUpRefusal` refuse that call as root-driven.
Every first pass (cli.go:671) and every hand pass (drive.go:121) of such a task therefore warns, never checks or starts the prime's dobby that drives the run, and names `lym beam start <beam>`, which refuses.
The decision's rule that the prime's dobby drives these tasks is broken at the one verb that keeps a driver live.

### [MEDIUM] A hand pass under a root-driven beam reads the wrong dobby's state

**Location:** internal/battencli/wire.go:829

**Issue:** `dobbyReading` reads the dobby state of the `ParentOf` worktree.
The beam's worktree exists but holds no live dobby, so the pass marks its own pid and misses the machine sleeps the driving dobby recorded.

### [MEDIUM] The driving orch's request-mail pointers leave out runs under root-driven beams

**Location:** internal/orchcli/rolerequests.go:93

**Issue:** `releasedRunSettings` keeps a task only when its `ParentOf`, or for a task with no status `ParentBeam`, equals the orch's beam.
Runs under a root-driven beam now post to the driving orch through `ParentOrchName` and `DriverOf`, so the mails those runs' settings turn on reach an orch whose prompt holds no pointer to them.

### [MEDIUM] Owned-elsewhere refusals name `lym adopt <root-driven beam>`

**Location:** internal/boardengine/owners.go#AdoptSubject

**Issue:** `AdoptSubject` returns the first beam project above an entry, a root-driven beam included.
Its callers word ways forward with it: `namedEntries`' task refusal, `loomcli/ownercheck.go:97`, `loomcli/pawlwiring.go:363`, `beamcli/land.go:611`, `beamcli/dobbydeps.go:557` and `:1164`, `fabriccli/anchordeps.go:165`, `machinecli/forget.go:261` and `pairteardown`.
An operator who follows such a refusal turns the beam self-driven, where the decision moves the beam and its tasks with root through `lym adopt root`.

### [MEDIUM] Beam-Await stops and starts no dobby for a root-driven beam

**Location:** internal/loomcli/pawlwiring.go:136

**Issue:** `DobbyLive` reads the driving dobby through `landingDobbyWorktree`, but `StopDobby` and `StartDobby` return early for a root-driven beam.
`noticeDownDobby` (beamawait.go:250) can then find the driver down with no seam to bring it back.
After a no-op restart, the interrupted-landing path (beamawait.go:224) and `refuse` (beamawait.go:471) still post that the dobby restarted.

### [MEDIUM] Beam-Await's dobby-down notice names a start the diff refuses

**Location:** internal/pawlengine/beamawait.go:266

**Issue:** The notice names `lym beam start <beam>` for a root-driven beam, and `beamUpRefusal` now refuses that command.
The change description lists this as a follow-up gap, but the decision record holds no ruling that accepts it, so the goal's "the prime's orch and dobby drive its tasks" is only partly built.

### [MEDIUM] A root-driven beam's change description is never rewritten

**Location:** internal/dobbyengine/describe.go:295

**Issue:** The describer step runs only for the dobby's own beam slug.
A root-driven beam, which `lym beam create` now makes by default, has no dobby, and the driving dobby does not take this step over.
The change description lists the gap, and no ruling accepts it.

### [LOW] The standing-move check of an adopt misses a root-driven beam's member runs

**Location:** internal/adoptcli/foreground.go:78

**Issue:** `movedRuns` runs over the owners read before the write, so `movingParent` walks a member task past the still root-driven beam to the prime.
The task is then left out of the list `refuseStandingMove` checks.
`takeOverRuns`, which re-reads the owners after the write, does include it.

### [LOW] A root-driven create settles by string, not by registry

**Location:** internal/boardengine/ownerplan.go:190

**Issue:** The root-driven branch compares the effective owner to `req.Machine` as strings.
A prime owner recorded under a former name of this machine reads as here everywhere else, yet here it lands the beam in `lost`.

### [LOW] Adopt's `--all` help and doc are stale

**Location:** internal/adoptcli/cli.go:86

**Issue:** The help reads "adopt root and every open beam project", and `doc.go:14` reads the same way, but `--all` now passes over root-driven beams.

### [LOW] The overview's `lym beam start --all` line is stale

**Location:** docs/overview.md:959

**Issue:** The line still says the command starts every beam this machine owns.

### [LOW] The project-record lock refusal names an orch a root-driven beam lacks

**Location:** internal/boardengine/runlock.go:144

**Issue:** The refusal names "the beam's own orch", which a root-driven beam does not have.

## Rejected

- Focus 1, the VS Code workspace: not a defect. `LayOutHubWorkspace` (internal/fabriccore/hubworkspace.go:57, :90-96) lists every pair in the hub file, so the root-driven beam's worktree shows with no change.
- Focus 2, the owner setter's paths: a new root-driven beam, a re-run over an existing self-driven beam, `Takeover` and `settleOwnerWrite` through `Effective` were traced and are correct, apart from F9. Create's `recorded` test and `result.RootDriven` agree with what `planOwnerWrite` writes.
- Focus 3, `lym adopt root` moving the runs under a root-driven beam: correct. `takeOverRuns` uses owners re-read after the write, so `lym adopt <beam>` moves the beam's members after the mark is cleared.
- Focus 4, driver walkers: `DrivingBeam` walks board project links, and the two `DriverOf` resolvers walk run parents. They answer different questions, so the split is justified, and on the same input they agree.
- Focus 5, hub slots: a run under a root-driven beam counts once, as the driver's own, and as another dobby's run for every other dobby. `MachineLandings` with a nil map keeps every run, which is correct.
- Focus 6, landing episodes: the dobby's own beam keeps `State.Land`, the `EpisodeSet` signatures match the logger API, and the notice reaches the nearest live orch.
- Focus 8, the get envelope move: a pure move plus the new `driven` key.
- Focus 9, the file-length ratchet: both entries are lowered.
