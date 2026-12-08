---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/dobbyreads.go#DobbyParents.Of
    summary: The dobby's owner readers now take a pair's parent from a second exported resolver, hubgeom.ParentOfRecorded, against PATTERN-owner-machine's rule that the parent comes through hubgeom.ParentOf alone.
    fix: "Keep hubgeom.ParentOf the one exported parent resolver. In internal/hubgeom/parentof.go, fold ParentOfRecorded's body back into ParentOf, so it is no longer exported or called anywhere. In internal/battencli/dobbyreads.go DobbyParents.Of, first call fabricengine.ReadOriginFor(c.prime, slug), which battencli already imports, to learn whether an origin record exists. Then call hubgeom.ParentOf(c.prime, slug) for the answer. Keep the answer in c.known when the record existed before the call, and in c.boardDecided otherwise. The order matters: a record that appears between the two reads is then cached only as board-decided and is dropped at the next ForgetBoardAnswers. It is never kept for good with a board answer. Return either read's error uncached. Rewrite the DobbyParents doc comment to match, and keep TestDobbyParents_ReadsABoardDecidedParentAgainOnceForgotten passing."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/beamcli/dobbydeps_integration_test.go#TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick
    summary: No test pins that the dobby's TickStarts calls parents.ForgetBoardAnswers, the wiring that fixes the prime dobby listing a beam member; drop it and every test stays green.
    fix: "Extend TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick (tier 1, which already calls deps.TickStarts()). In the first board it writes, add a released task entry, for example slug m, kind task, no project and no status. Read deps.Tasks() and assert m's TaskView.Parent is the prime's name. Then rewrite the board with m under the beam b (\"project\":\"b\"). Assert deps.Tasks() still gives the prime's name before deps.TickStarts(), and gives b after it. Unverified: that DobbyTasks lists a released task from that board shape with its Parent set; read internal/battencli/dobbyreads.go DobbyTasks before writing the rows."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/starts.go#firstPassExited
    summary: A first pass a live batten driver refused before that driver wrote the run's status file exits 82 but falls to the default branch, so it is recorded as a refused start and the orch is mailed, against the entry's 'never mails the orch about it'.
    fix: "In firstPassExited's switch in internal/dobbyengine/starts.go, add PassExitDriverLive to the no-refusal case: case exit.Code == PassExitCovered || exit.Code == PassExitDriverLive. In the function's doc comment, add that a pass a live batten driver refused is no refusal either. Add a row for exit 82 with no status file beside the covered first-pass case in the existing first-pass exit test in internal/dobbyengine, asserting no start refusal and no notice."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:955
    summary: "The dobby paragraph says a [run watch] stop is told only once the run's arbiter no longer holds it, but the diff adds a second hold: a batten stop is told only once batten's driver lock is free, unless a pause or cancel covers the run."
    fix: "In docs/overview.md line 955, extend 'a stop told only once the run's arbiter no longer holds it' to also say a batten stop is told only once its live batten driver lets go of the run, unless a pause or a cancel covers it."
---

### [BLOCKING] A second exported parent resolver breaks PATTERN-owner-machine

**Location:** `internal/battencli/dobbyreads.go#DobbyParents.Of`, with `internal/hubgeom/parentof.go:54`

**Issue:** `pattern/PATTERN-owner-machine.md:46` reads "The parent comes through `hubgeom.ParentOf` alone, the one resolver every owner reader is handed".
Its `## Pair parent` rule (line 96) allows "only `ParentBeam` and hubgeom's one `ParentOf`".
The diff exports `hubgeom.ParentOfRecorded`, moves the resolution body into it and leaves `ParentOf` a wrapper.
`DobbyParents.Of` now resolves through `ParentOfRecorded`, and `internal/beamcli/dobbydeps.go:450,505,559` hands `parents.Of` to `owners.Effective` and `AdoptSubject`.
Today both functions give the same answer.
But the rule names one resolver, and the diff adds a second exported entry point that any later reader can call.
No declared PATTERN change licenses it.

### [MEDIUM] The per-tick forget of board-decided parents is untested at its wiring

**Location:** `internal/beamcli/dobbydeps_integration_test.go#TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick`

**Issue:** `TestDobbyParents_ReadsABoardDecidedParentAgainOnceForgotten` calls `ForgetBoardAnswers` by hand.
Nothing checks that the dobby's `TickStarts` (`internal/beamcli/dobbydeps.go:485-488`) calls it.
That call is the fix for #407.
Dropping it would bring back the prime dobby driving a beam's member, and every test would still pass.

### [LOW] A live-driver refusal of a first pass still mails the orch

**Location:** `internal/dobbyengine/starts.go#firstPassExited`

**Issue:** `passExited` counts `PassExitDriverLive` as no failure, but `firstPassExited` exempts only `PassExitCovered` (`starts.go:731`).
Take a first pass that meets another driver's lock before that driver's first status write.
`claimed` is false, so exit 82 falls to `default`.
`refusedStart` then records "a batten driver already drives this run" with backoff, and `recordRefusal` notices the orch.
One way to reach it: a hand `lym batten run` on a newly released task races the dobby's start.
Another: a board move between a dobby's parent read and its first pass.
The window is narrow, but it contradicts the entry.

### [LOW] docs/overview.md does not name the new run-watch hold

**Location:** `docs/overview.md:955`

**Issue:** The dobby paragraph names the arbiter's hold as the one delay on a `[run watch]` stop line.
`driverSettles` (`internal/dobbyengine/runwatch.go:300`) adds a second one that the doc leaves out.

## Rejected

- Test economy (focus 6): the new `TestDriveVerb` row and the batten driver-lock row of `TestRunCmd_HeldRunLockRefusesNamingTheLockPath` pin different modules' public surfaces.
  The first pins sheddriver's `RefusalExit` contract and its zero default, which the loom driver relies on.
  The second pins batten's wiring of `PassExitDriverLive`.
  They do not duplicate each other.

## Focus verdicts

- `driverSettles` and a held lock while a stop needs the orch: the shed driver holds the lock only while it re-steps, waits out or has the arbiter judge a stop.
  Every stop that needs the orch, whether an operator-only awaiting stop, a relayed parent notice or a tackler's or arbiter's hand-back, ends the driver, and `DriveVerb` then frees the lock.
  A pause holds the driver, but it is `Covered` and so told at once.
  The stop is therefore told on the first listing after the hand-back. No defect.
- Other forward paths for the transient Worktree-Create stop: the autonomy forward wraps `RunWatch.Post` (`handRunWatchLine`), so it goes silent with the line.
  `runNotices` reads only the child's agents.
  The knock-off chase of a batten halt reads `settlingLive`, which is true while the driver lock is held, and it waits `beam.halt_chase_min` before chasing.
  Its operator-verdict Slack post needs a settled halt, which comes only at hand-back.
  Gate holds and parked runs are untouched. No defect.
- Child stops and a stale lock reading: `driverSettles` needs batten's own state not running.
  A child stop under a running batten still goes through `arbiterHoldsStop`.
  A kept view's stale `DriverLockHeld` lasts until the next probe tick re-lists every run (`passes.go:320`), as the summary claims.
  After a dobby pass exits, the slug in `exitsRead` re-reads it at once. No defect.
- Case 1 interleavings: board answers are forgotten at the head of each tick, before `drivePasses`.
  Once the beam's dobby makes the pair, the origin record decides and names the beam's worktree, and that answer is kept for good.
  A pair made mid-tick leaves at most one tick on the old board answer, and a pass it causes exits 82. No defect beyond F3.
- Exit 82 readers: `passExited` handles it, and `firstPassExited` does not (F3).
  The loom driver lock leaves `RefusalExit` unset and still exits 1, and no other binary or stencil reads the code.
  An older dobby reading 82 counts it as it counted 1.
  The two-way door and the `dobby` blast radius hold.
