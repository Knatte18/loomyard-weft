---
round: 2
ledger:
  - key: refused-attempt-unreadable-status-loses-judged-key
    rounds: [1]
    status: resolved
  - key: step-failure-after-handed-attempt-untested
    rounds: [1]
    status: resolved
  - key: both-stores-unreadable-doc-and-coverage
    rounds: [1]
    status: resolved
  - key: settled-stop-record-choice-unpinned
    rounds: [1]
    status: resolved
  - key: refused-attempt-doc-overclaims-at-moved-status
    rounds: [1]
    status: resolved
  - key: busy-step-closes-stop-comment-wrong
    rounds: [1]
    status: resolved
  - key: deps-stoprecord-doc-omits-fallback
    rounds: [1]
    status: resolved
  - key: loadstops-warn-stale
    rounds: [1]
    status: resolved
---

Round 1 left open one failure path of the refused-attempt hand-back, untested branches around the stop identity,
and comments or messages that misdescribed the behaviour.
Round 2 found all of these resolved, some by a fix and some by a rebuttal or an alternative the reviewer accepted,
and raised no new finding.

The round-2 reviewer noted that the `Deps.StopRecord` doc leaves out the case where both stores are unreadable.
The reviewer rejected it as below the bar for a new finding in an incremental round, so it has no key here.
