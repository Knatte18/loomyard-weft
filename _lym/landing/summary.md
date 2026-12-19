# Pass the red-first check for a bug fix that changes only prose

A fix for a `bug` entry that changes only prose, such as a stencil or a doc, has no test that can fail before it.
It needed a recorded `No test seam` decision, and the run held until someone else recorded one.

The red-first check now passes such a fix with no decision and runs nothing.
A diff that changes any code still needs a test that fails on the merge base, or one of the recorded decisions.
The bug-entry stencil fragment and the Discussion spec state the new pass.

## Design decisions

- Code judges the diff, not an agent: `gateslot.ProseOnly` requires every path changed from the merge base to `HEAD`
  to have the extension `.md`, compared case-sensitively.
- An empty diff is not prose-only.
- `loomshed.NewRedFirstGate` takes a merge base reader, wired from `Env.VerifyMergeBase`.
  A nil reader skips the new pass, and a failed merge base or diff read is an error.

## To check by hand

- In `contracts/stencils/darn/darn-fragment-bug-entry.md`, check that the test requirement,
  the hold on a diff with no test and the `Root-Cause:` trailer wording do not contradict the prose-only pass.

## Merge danger

**Door:** two-way
**Blast radius:** loomshed
