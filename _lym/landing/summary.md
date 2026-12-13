# Release triaged tasks in the triage step where the orch has the release

At `full`, a `[dobby triage]` line asked the orch to bundle notes into draft tasks and release none,
since each draft came back as the autonomy module's draft offer.
That offer goes out only once no waiting offer has changed for its ten-minute quiet window, capped at three windows,
and at `full` the `release-draft` row gives the release to the orch anyway, so the round trip only delayed it.

## What changes

- Where the `release-draft` row gives the orch the release for every note a triage or sweep line lists,
  each read under that note's own cell overrides,
  the line now asks the orch to release each task it makes in the same step (`internal/dobbyengine/triage.go`).
- Each note's item on such a line names what its task waits on:
  the open tasks that share a module label with the note and run or stand released,
  and the task made from each older note of the same line that shares a module label with it.
  The orch sets those as the task's `depends_on`, less a task it bundles itself, before it releases it.
- `NoteView` gains `ModuleLabels` and `ModuleWaits`.
  The hub wiring fills them from the board's label vocabulary, read from the dobby's worktree layers at each read of the notes (`internal/beamcli/dobbytriage.go`).
- The orch's triage instructions (`contracts/stencils/autonomy/autonomy-kind-triage.md`, `contracts/orchrole/role-triage.md`)
  say how to settle such a line: set the waits with `lym board set-deps`, then release, unless the body records an operator hold.
- The `release-draft` row's text now names a triage line's release beside the draft offer; `docs/overview.md` and the package doc follow.

Lines at a level where the row reads `operator`, lines whose notes carry an override taking the release from the orch,
and drafts made outside triage keep the draft offer as before.

## Design decisions

- A line releases only when every listed note's reading gives the orch the release.
  A mixed line keeps the draft-offer wording, so an override on one note is never bypassed by bundling it with another.
- A note waits only on older notes of its line, so two drafts of one line never wait on each other and the board's cycle refusal is never reached.
- The triage agent's own writes are unchanged: its row still makes drafts and releases none,
  so the tasks it makes still reach the orch as draft offers.
  A line it hands on to the orch asks for release only of the tasks the orch makes from it.
- The waits on running or released tasks are computed board-wide, as the draft offer computes them.

## Tests

- `TestTriageStep_ListsCoveredNotesByCadenceAndLevel`'s `OneLinePerLevelEachAskingItsOwn` now pins the release wording at `full` and the exact waits of two notes sharing a module label,
  and a new `AReleaseDraftCellAtOperatorKeepsTheDraftOffer` pins that an override keeps the draft offer and names no wait.
- `TestTriageAgent`'s `AFailedStartPostsTheLineAsToday` reads the release wording on the line it posts at `full`.
- `TestHubIntakeDeps_ReadsTheBoard` pins a note's module labels and the running task sharing one.

## Merge danger

**Door:** two-way
**Blast radius:** triage
