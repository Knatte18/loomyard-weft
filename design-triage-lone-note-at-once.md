# Make a lone triaged note a task on its first line

`triage-lone-note-at-once` · Task · enhancement, orch, stencil · running · Code-Burler-Review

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
