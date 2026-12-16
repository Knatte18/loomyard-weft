# Triage at full releases its tasks and takes notes that wait on a task

At `beam.autonomy: full`, a note the triage agent takes now ends as a released task in the same step, with no hand-off to the orch that can stand.

## Problem

- The triage agent's prompt told it to leave every note carrying `depends_on` out as `waits`,
  and the board's triage guard refused a create write from such a note.
  A note waiting on an open task never became a task, and the agent's settle line listed it as waiting on every line.
- The agent's writes made draft tasks only ("releasing none").
  Each draft stood until the orch acted on the `[dobby triage-agent]` line that asked for its release,
  so while the orch was busy, drafts stood on the board for many minutes.

## Change

- **Board guard** (`internal/boardengine/triageguard.go`):
  - A create write refuses only a note whose `depends_on` names an open note.
    A wait on any other entry stays on the task, and the queue holds the task until it lands.
    A merge may carry its folded notes' `depends_on` in its payload; any other new wait is still refused.
  - `TriageRecord` gains `Releases`.
    While it is set, the strand may change a task of its listing by the release write:
    its `depends_on`, and its status from draft to released.
    A task labelled `feature` is never released this way, and every other field change is refused.
- **Dobby** (`internal/dobbyengine`):
  - Where the `release-draft` row gives the release for the line's notes (`orchReleases`, renamed `triageReleases`),
    the agent's prompt opens the release write and each note's item words its waits, and the record opens it to the board.
  - The settle line names the tasks the board reads as released and asks the orch nothing.
    It is no longer forced past `beam.orch_wake_batched`, since it asks nothing.
    A hand-on still asks the orch to release the agent's tasks that are still drafts.
- **Rows and texts**: the `triage-agent-darn` and `release-draft` row texts say the agent releases its own tasks at `full`,
  and their cells are unchanged.
  The agent's stencil, the orch's triage role and the overview group a note that waits on an open task like any other,
  and keep only a note that waits on a note out.

## Design decisions

- The agent's release follows the `release-draft` cell under each note's overrides, the same rule that decides whether a line to the orch asks for the release.
  An override that sets that cell to `operator` keeps the agent's tasks as drafts.
- A parked note and a note with `triage_skip` stay notes, as before.
- A task the agent leaves in a project other than a done project, a beam or the bundled-fixes project stays a draft.
  The prompt says so, mirroring the orch's rule, and the draft offer releases it with its project.

## Tests

- `TestTriageStrandGuard`: new rows cover a note waiting on a task being promoted with its wait,
  a merge carrying a folded note's wait, and a release write that sets `depends_on` and releases.
  They also cover the refusal of a note waiting on a note (promoted or folded),
  a release with no release write open, the release of a `feature` task, and a release write that changes a title.
- `TestTriageAgent`: the first line's record and prompt open the release write.
  A settle of an agent that released names `tasks released:` and asks nothing,
  and the hand-on rows still ask for the release.

## Merge danger

**Door:** two-way
**Blast radius:** triage
