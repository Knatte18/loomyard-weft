## Goal

```markdown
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


## From issue #308

Imported from [issue #308](https://github.com/Knatte18/loomyard/issues/308).

## What happened

During fixing code review round 1, a finding's `fix` key proposed a list of packages and callers on the description's `**Blast radius:**` line.
That line accepts one word only.
The fixing agent applied the proposal as written, and only the self-check's proposal lens caught the error.

## Why it is abnormal

The agent reports that neither the review rubric's "names less than the diff can break" bullet nor the fix instructions mention the one-word limit.
A reviewer can therefore propose a fix that the description check rejects, and a fixer has no instruction that would stop it from applying it.

## What to do

- State the one-word rule for `**Blast radius:**` in that rubric bullet.
- Or have the fix instructions require `lym loom validate-description` after any edit to the summary.

Provenance: task `push-backoff-test-sleeps`, note `burler-code-r1.md`.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-29): No test seam: the fix is stencil prose only

Decision: The change edits only contracts/stencils/loom/loom-rubric-code-review.md and contracts/stencils/burler/burler-step-fix.md and changes no Go behavior, so it carries no red-first test. The writer checks that the stencils render and that the repository's stencil checks pass.

Rationale: A test asserting a stencil's static prose would itself be a test-economy finding, and no test can fail on the merge base and pass with a prose-only fix.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - refused-fix-sentence-overrides-disposition-order (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
