# Code review fix on the change description can be invalid: review and fix stencils name neither its format nor validate-description

`review-fix-description-format` · Note · bug, burler, stencil, loom

Imported from [issue #300](https://github.com/Knatte18/loomyard/issues/300).

## What happened

In round 1 of a loom code review, a finding's proposed fix asked for prose in the `**Door:**` and `**Blast radius:**` lines of the change description.
The description validator refuses prose there.
The fixer applied the fix and wrote an invalid section, which only the self-check forks caught.

The friction note, in full:

> F2's proposed fix asked for prose in the `**Door:**` and `**Blast radius:**` lines, which the description validator refuses.
> Neither the review nor the fix instructions name that format or point at `lym loom validate-description`, so the section was written invalid and only the self-check forks caught it.
> A review rubric that checks a `fix` on the change description against its spec would avoid this.

## Why it is abnormal

The change description has a fixed format (`contracts/specs/loom-final-summary-spec.md`) with its own validator.
The Describe and darn writer stencils name both and require a clean `lym loom validate-description` run.
A search of `contracts/stencils/burler` and `contracts/stencils/loom` for the spec name and the verb found no mention of either, so a reviewer can propose, and a fixer can apply, an edit the validator rejects.

## What to do

- In the code review rubric (`contracts/stencils/loom/loom-rubric-code-review.md`), require a proposed fix on the change description to conform to the final-summary spec.
- In the fix step instructions, have a fixer that edits the change description run `lym loom validate-description` before ending its turn.

Provenance: task `autonomy-unattended-level`, friction note `burler-code-r1.md`.
