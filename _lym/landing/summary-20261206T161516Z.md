# Code-review rubric: loosened-check fixes ask only for reachable evidence

A code review of a change that removed test cases told the fixer to cite, for each removed case, that case's own test time as the measured cause of its `Loosened-Check:` trailer.
A test-run log holds a test's time only from a run that ran that test.
A case the branch removes no longer runs on the branch, so its time exists only in a run of the review base, and the fixer never runs the base.
For most of the removed cases the fixer had no figure to cite and could not follow the finding.

The `Loosened checks` bullet of `contracts/stencils/loom/loom-rubric-code-review.md` now bounds what such a finding's fix text may ask for:
a figure the range's commits, the change description or a repository file already holds,
a measurement the fixer can take on the branch's own tree, a revert of the loosening, or the dropped check moved into a test.
It never asks for a figure only a run of the review base could give, such as a removed case's test time.
When the change's agreed scope asks for the removal and no reachable figure names its cause,
the finding is filed as class `decision` at severity MEDIUM, and the fixer leaves the removal in place and defers it for a ruling.

## Design decisions

- The fix is on the review side, not in the test-run logs.
  The logs already carry each executed test's time in its `--- PASS` line.
  Recording more there would still give no time for a case the branch removed, since only a run of the base executes it.
- No test is added.
  The change is rubric prose only, and a test asserting that prose would itself be a finding under the rubric's test-economy rule.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
