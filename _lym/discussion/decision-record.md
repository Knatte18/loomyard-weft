## Goal

```markdown
## Seen

Triage bundles a covered note only in a group of two or more, or when the line lists it as due (`contracts/orchrole/role-triage.md`, the grouping rule).
A lone note waits `beam.triage_wait_h` after its line before it comes back as due and becomes a task,
on top of the `beam.triage_batch_min` it already waited to be listed.
With batch_min 15 and wait_h 1, a lone enhancement note waits about 75 minutes;
with the shipped defaults, 60 minutes and 24 hours.
The batch window already gives notes filed close together their chance to share a line,
so the second wait buys little bundling and costs the operator a long delay on small fixes.

## Idea

A line's group of one becomes its own task at once, like a bundle, with profile `light`.
`beam.triage_wait_h` keeps only its sweep role: a note no line took, or one whose `triage_skip` was cleared, comes back after it.
The triage role text, the triage agent stencil, and the triage agent's write rules in `internal/dobbyengine` follow,
with their docs and the README.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - docs-claim-every-group-becomes-task-at-every-level (class consistency, severity MEDIUM, open in rounds 1)
  - lone-note-depends-on-escalates-every-line (class design, severity MEDIUM, open in rounds 1)
  - lone-note-no-proposal-below-full (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
