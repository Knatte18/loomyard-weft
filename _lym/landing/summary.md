# Test that the Describe row asks its lead to undo a stray edit

The Describe row's `clean` gate entry runs `loomshed.NewUndoCleanGate` instead of `loomshed.NewCleanGate`,
because the Describe lead never commits and must put a stray edit back instead.
`TestUndoCleanGate` covers the gate on its own, but no test showed that `describeEntry` swaps it in.
A regression in that swap would let the Describe lead be told to commit its stray edit after code review.

## Changes

- `TestDescribeEntry_CleanGateAsksToUndoAStrayEdit`, a tier-1 test in `internal/shedrecipe/entries_describe_integration_test.go`,
  builds the Describe row with a `clean` gate over a git repository holding an uncommitted edit.
  It runs the producer through a fake seat runner, then runs the `clean` entry of the table the runner received.
  It checks that the gate fails naming the file, asks the lead to put the file back and never commit, and does not ask it to commit.

## Design decisions

- The test sits in its own `_integration_test.go` file beside the tier-0 `describeEntry` tests,
  following the HardenFix row's tier-1 test, since it needs a git repository.
- It reads the gate from the table the seat runner receives rather than from `describeEntry`'s internals,
  so it also checks that the swapped gate reaches the lead.

## Merge danger

**Door:** two-way
**Blast radius:** tests
