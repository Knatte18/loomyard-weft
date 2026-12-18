## Goal

```markdown
`lym adopt <slug>` makes a root-driven beam self-driven: it records an owner, and `lym beam start` then runs the beam's own dobby and orch.
Nothing does the reverse, so a self-driven beam stays self-driven for the rest of its life.

## Work

- Add a verb that makes a self-driven beam root-driven again, run from the machine that owns it.
- It stops the beam's dobby and orch, clears the beam's owner and sets the root-driven mark.
  Then the dobby and orch of the nearest self-driven worktree above it drive its tasks and ask its landing, as for a new beam.
- Runs in flight keep going and are picked up by the driving dobby above; nothing is restarted or lost.
- It refuses, naming the way forward, on a machine that does not own the beam, and on a beam that is already root-driven.
- Update the beam docs where they say only `lym adopt` changes how a beam is driven.

## Tests

One test takes a self-driven beam with a released task to root-driven and shows the dobby above it starting that task.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - root-drive-self-ends-in-target-orch-pane (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
