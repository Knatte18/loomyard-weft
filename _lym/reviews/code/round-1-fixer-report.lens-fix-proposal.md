```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposed fixes (F1's re-read, F2's seam test) that the fixer carried out as proposed.

**1. LOW: the new comment in `unrecordedBlockers` (`internal/runpusher/parent.go`) says more than the code guarantees.**

- The comment reads "A run that finished since the first read recorded its landing before it released its locks."
- `recordLanding` in `internal/landingshed/finalize.go` (around lines 976-990) records nothing when reading the head fails.
- It also only logs a failed `RecordLanding`, and neither failure changes the verdict. So a run can finish with no record.
- `RunPastFinalize` also answers true for a pair that is gone, which says nothing about a record.
- The skip itself is still acceptable: `prepareParent` records a past, not-done run on the next pass.
- A comment that holds: "A run can finish after the first read; one past its Finalize is no blocker."

F2: I found no case where the proposed test is wrong or breaks something else.

Outside the finding's ordering, so not counted: a run that records its landing and then halts (not done) after `entry` was read would still be refused as unrecorded. The fix does not make this worse.

No throwaway repositories created.

Tool calls:
- A grep of `internal/landingshed/finalize.go` around `recordLanding`, because my context held only the review's line citation and not the code.
