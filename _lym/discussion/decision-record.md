## Goal

```markdown
## Seen

On 2026-12-16 the loomyard hub ran at `beam.autonomy: full`, and triage still left work standing:

- The triage agent left the notes `gitshim-faster-commit` and `tenting-shim-only` as notes,
  because each carried `depends_on` an open task; its lines listed them as "notes waiting", line after line.
  The operator had to ask for them to become tasks.
- The triage agent made draft tasks, as the `triage-agent-darn` row says ("releasing none"),
  and each stood as a draft until the orch acted on the triage mail under the `release-draft` row.
  While the orch was busy, drafts stood on the board for many minutes.

## Idea

At `full`, a note triage takes ends as a released task in the same step, with no hand-off that can stand:

- A note whose `depends_on` names an open entry is triaged like any other.
  The task made from it carries that wait in its own `depends_on`, and the queue holds it until the wait lands.
  Only a parked note, a note with `triage_skip`, and a note that waits on a note stay notes.
- The triage agent sets each task's `depends_on`, the waits its notes name and the chains the overlap notice asks for,
  and releases the task itself, unless the task carries the `feature` label, whose release stays the operator's.
  The `triage-agent-darn` and `release-draft` rows of the autonomy table say so at `full`, and stay as they are at `off` and `halts`.
- The triage mail to the orch then reports what was made and released, and asks nothing of it.

The rows, the triage role's text and the dobby's triage line change together.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - release-write-project-exception-keeps-drafts (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-d6f32b -->
- Ruled by arbiter on 2026-12-16, on finding F4, at round 1 at Code-Bouncer of run triage-full-releases: In scope, and the finding's "leave the code in place" does not stand: delete from triageAgentReleaseWrite in internal/dobbyengine/triageagent.go the sentence that keeps a task in a project other than a done project, a beam or the bundled-fixes project a draft, so the agent releases such a task like any other; keep the feature and operator-hold exceptions, and leave the orch's own project rule in role-triage.md and autonomy-kind-triage.md as it stands.
<!-- /lym:ruling arbiter-r1-d6f32b -->

<!-- lym:ruling parent-d93137 -->
- Ruled by parent on 2026-12-16, on finding F4: Drop the project exception: the triage agent releases a task in any project whose chain resolves beam.autonomy to full; at another level it stays a draft. The operator wants no drafts at full.
<!-- /lym:ruling parent-d93137 -->
