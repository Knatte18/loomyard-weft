## Goal

```markdown
# Part 1: the reviewer fix key asks for a message the fixer may not send

Imported from [issue #315](https://github.com/Knatte18/loomyard/issues/315).

## What happened

In a Code-Review round, the burler reviewer wrote a finding on a `bug` entry whose `fix` key told the fixer
to ask the parent, with `lym creel post --parent --expect-reply`, to record a `No test seam` entry.
The fixer could not carry that step out:
`contracts/stencils/burler/burler-template-fixer.md` forbids any message about the review
except the one flag on a mistaken or redundant parent ruling.

The friction note says:

> F2's `fix` key told the fixer to ask the parent to record a `No test seam` entry with `lym creel post --parent --expect-reply`.
> The fixer prompt forbids any message about the review except the one flag on a mistaken ruling, so that step could not be carried out.

The fixer report disposed of the finding as `deferred`:

> the parent's No test seam entry is not recorded and was not asked for: this session may message the parent only to flag a ruling.

## Why it is abnormal

The reviewer can prescribe a step the fixer is forbidden to take.
Here a BLOCKING finding was deferred and went on to the arbiter, although its code change had been made;
only the record entry was missing.

## What to do

Make the two stencils agree. Either:

- tell the reviewer, in `contracts/stencils/burler/burler-review-format.md`, that a `fix` key never asks the fixer
  to message anyone, and say how a finding that needs a parent record is classed and routed; or
- let the fixer send the `No test seam` request when a `fix` key calls for it,
  as an exception in `burler-template-fixer.md`.

## Provenance

Task `darn-asks-parent-for-test-run`; note `burler-code-r1.md`.

# Part 2: the fixer checks a changed test still fails with the defect in place

Imported from [issue #312](https://github.com/Knatte18/loomyard/issues/312).

## What happened

In a Code-Review fixing round, a finding's `fix` key proposed moving a test's only assertion of a behaviour to a later point in the test.
At that point another code path had already produced the asserted effect, so the test no longer failed without the code it was meant to cover.
The fixer applied the change as proposed and did not run the test with the defect in place.
The fix self-check fork caught the vacuous test.

## Why it is abnormal

`contracts/stencils/burler/burler-step-fix.md` has the fixer weigh each finding's premise and its proposed change,
but nothing in it asks the fixer to show that a test it added or changed still fails when the covered code is broken.
A passing gate cannot tell a vacuous test from a sound one, so only a later reader can catch it.
A round that names no fix fan has no self-check to do so.

## What to do

Add a rule to the fix step: after adding or changing a test's assertions, break the covered code, run that one test through `lym gate test`, confirm it fails, and restore the code.
Consider asking the same of a reviewer whose `fix` key moves or weakens an assertion, or have it name the fact as unverified.

Provenance: task `autonomy-refusal-own-tick`, note `burler-code-r1.md`.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-30): No test seam

Decision: The fix adds no test: it changes only prompt wording in contracts/stencils/burler/burler-review-format.md and burler-step-fix.md, with no Go code change.

Rationale: The bug is an agent obeying stencil text. A test could only assert that a sentence exists in a stencil, which the repository's testing rules forbid (no wording or snapshot tests for text only an agent reads) and which pins no behaviour.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - closed-scope-brief-omits-bug-entry-exception (class decision, severity MEDIUM, open in rounds 1)
  - range-missing-root-cause-trailer (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
