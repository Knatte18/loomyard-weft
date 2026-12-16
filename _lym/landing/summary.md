# Triage agent at full releases its tasks and takes notes that wait

At `beam.autonomy: full`, a note the triage agent takes now ends as a released task in the same step.
Before this change two things left work standing at `full`:

- A note whose `depends_on` named an open entry stayed a note, and the triage line listed it as waiting, line after line.
- The agent made draft tasks and handed the release to the orch, so drafts stood on the board while the orch was busy.

## What changes

- A note whose `depends_on` names an open entry is triaged like any other.
  The task made from it carries that wait in its own `depends_on`, and the queue holds it until the wait lands.
  A bundle's task carries the union of its notes' waits.
  Only a parked note, a note with `triage_skip`, a note with `outsider_text`, and a note that waits on another open note stay notes.
- Where the `release-draft` row gives the release, the triage agent gets a release write.
  It sets each task's `depends_on` with `lym board set-deps`: the waits its notes name, and the chains the overlap notice asks for.
  It then releases the task with `lym board set-status`, unless the task carries the `feature` label or its body records an operator hold.
  The release write opens where the `triage-agent-darn` and `release-draft` rows give it, and no project exception limits it.
- The `triage-agent-darn` and `release-draft` rows of the autonomy table say so at `full` and stay as they were at `off` and `halts`.
- The `[dobby triage-agent]` line reports the tasks made and the tasks released, and asks the orch nothing.
  It is no longer sent at once for a release: it is batched like any other settle line where `beam.orch_wake_batched` lists `lym-settle`.
  A line the agent hands on still asks the orch to release the tasks the agent left drafts.

## Design

- `internal/boardengine/triageguard.go` bounds the agent's board writes.
  `TriageRecord` gains `Releases`, which the dobby sets only where the agent holds the release write.
  `judgeTriageRelease` passes a change to a listed draft task only when it changes `depends_on` and the status from draft to released.
  It refuses a status other than released, a change to a task that is no longer a draft, and the release of a `feature` task.
  With `Releases` unset it refuses any change to a made task, as before.
- `judgeTriageCreate` no longer refuses a note that carries `depends_on`.
  It refuses only a note that waits on an open note (`waitedNote`), and lets the task's `depends_on` grow by the removed notes' waits.
  `judgeTriageRemove` applies the same rule to a note folded into a bundle.
- `internal/dobbyengine/triageagent.go` appends the release write to the prompt where `triageReleases` holds for the line's notes, and writes `Releases` into the triage record.
  The settle line gains `tasks released:`, read from the board; when the board cannot be read it says so.
  The hand-on line now asks for a release only for tasks the board still reads as drafts.
- The beam triage-agent stencil, `contracts/orchrole/role-triage.md`, `contracts/stencils/autonomy/autonomy-kind-triage.md`, the action table in `internal/stopclass/actions.go`, the dobby's triage text, `README.md`, `docs/overview.md` and the package docs change together to match.
- The orch's own rule in `role-triage.md` and `autonomy-kind-triage.md` still leaves a task in a project other than a done project, a beam or the bundled-fixes project a draft for the draft offer.
  Only the agent's release write dropped that exception.

## To check by hand

- The orch's text in `contracts/orchrole/role-triage.md` and `contracts/stencils/autonomy/autonomy-kind-triage.md` keeps the project exception that `triageAgentReleaseWrite` in `internal/dobbyengine/triageagent.go` no longer has.
  Check that the two agree on which tasks the agent releases and which the draft offer releases, for a task in an ordinary project.
- Run a triage line at `full` with a note that has `depends_on` on an open task, and confirm the task is made with that `depends_on` and released.
- Confirm that a `feature` task made from a note stays a draft, and that the agent's line is then handed on or left to the draft offer.
- The change adds and updates tests in `internal/boardengine/triageguard_test.go` and `internal/dobbyengine/triageagent_test.go`; run both packages.

## Merge danger

**Door:** two-way
**Blast radius:** triage
