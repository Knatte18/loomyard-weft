---
round: 2
ledger:
  - key: weaver-batch-wait-closes-at-attempt-end
    rounds: [1]
    status: resolved
  - key: merge-danger-blast-radius-omits-dobby
    rounds: [1]
    status: resolved
  - key: tip-without-state-file-drops-earlier-waits
    rounds: [1]
    status: resolved
  - key: webster-state-path-second-derivation
    rounds: [1]
    status: resolved
  - key: phase-review-comment-omits-hardener-rows
    rounds: [1]
    status: resolved
---
Round 1 raised the batch-wait bounding defect for Weaver, the history walk skipped when the tip lacks a state file,
the blast radius omitting dobby's stall bound, a second derivation of Webster's state path,
and an incomplete `PhaseReview` comment.

Round 2 found each resolved and raised nothing new.
The history-walk key was accepted as fixed differently:
a tip holding either state file walks both histories, and a tip holding neither walks nothing.
