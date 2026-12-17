---
round: 2
ledger:
  - key: api-error-end-unrecognized-by-producers
    rounds: [1]
    status: resolved
  - key: revived-session-ended-at-next-api-error
    rounds: [1]
    status: resolved
  - key: undelivered-resend-leaves-stall-unbounded
    rounds: [1]
    status: resolved
  - key: stall-bound-counts-pause-and-sleep
    rounds: [1]
    status: resolved
  - key: usage-limit-read-before-transcript-lands
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: finished-run-resent-at-zero-retries
    rounds: [1]
    status: resolved
  - key: api-error-judge-spends-a-bounce
    rounds: [1]
    status: resolved
  - key: overview-api-error-ends-out-of-date
    rounds: [1]
    status: resolved
  - key: usage-limit-stall-unbounded
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: reattach-restarts-stall-bound
    rounds: [1]
    status: resolved
  - key: stale-api-error-comments
    rounds: [1]
    status: resolved
  - key: change-description-understates-reach
    rounds: [1]
    status: resolved
---
Round 1 found the new api-error end unrecognized by the producers, several faults in the stall bound itself, and documentation and description gaps.

Round 2 resolves all of these but two.
The usage-limit read now waits on a stall's first bound, but not on a re-sent turn's new failure inside the bound.
The unbounded usage-limit stall stays as a decision: the arbiter ruled to accept the gap and keep the code, and the follow-up is filed as a board note.

The review also notes, below BLOCKING and without raising it, that a later Wait over a never-re-sent stall starts its first bound over, because `readAt` is the read time and not the line's stamp.
