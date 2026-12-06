# Code-review rubric: loosened-check fixes ask only for reachable evidence

A code review that finds a removed or loosened check could tell the fixer to supply a per-test time for each case the change removed.
A gate log holds a test's time only from a run that ran that test.
A removed case never ran on the branch, so only a run of the review base could give its time, and the fixer runs no tree but the branch's.
The rubric gave the fixer no other way to answer such a finding.

The change edits the `Loosened checks` bullet in `contracts/stencils/loom/loom-rubric-code-review.md`.
The fix text of such a finding now asks only for evidence reachable from the branch:

- a figure the range's commits, the change description or a repository file already holds;
- a measurement taken on the branch's own tree;
- a revert of the loosening;
- the dropped check moved into a test.

It never asks for a figure that only a run of the review base could give, such as the time of a test or case the diff removes.
When the expected outcome is the removal and no reachable figure names its cause,
the reviewer files the finding as class `decision` at severity `MEDIUM`.
Its fix text tells the fixer to leave the removal in place and defer the finding upward.

Closes #408

## Design decisions

- The fix is to the rubric's prose.
  The other option in the issue, recording per-test times in the gate log, would not help:
  a removed case's time exists only in a run of the review base, which no step runs for the fixer.
- No test is added.
  A test asserting rubric prose would itself be a test-economy finding under the rubric.

## Check by hand

- Read the new sentences in the `Loosened checks` bullet and confirm the four kinds of reachable evidence and the `decision` fallback match what a fixer can do on the branch.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
