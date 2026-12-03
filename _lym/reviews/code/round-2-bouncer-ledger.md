---
round: 2
ledger:
  - key: runners-read-verb-state-from-runenv
    rounds: [1]
    status: resolved
  - key: gitrepo-updateref-unconditional-overwrite
    rounds: [1]
    status: resolved
  - key: weftendedbyorigin-opens-gitrepo-outside-reader
    rounds: [1]
    status: resolved
  - key: lockfree-fetch-escapes-remote-refs-lock-guard
    rounds: [1]
    status: resolved
  - key: tracked-on-dirtiness-no-refusal-test
    rounds: [1]
    status: resolved
  - key: set-aside-tag-no-engine-test
    rounds: [1]
    status: resolved
  - key: per-call-readers-inside-a-run
    rounds: [1]
    status: resolved
---

Round 1 raised seven findings, and round 2 resolved all of them with no new finding.
F1 (`runners-read-verb-state-from-runenv`) was fixed by moving the push branch, the pair push's side and the anchor change's look error onto the emitted actions.
The remaining six were local corrections, each confirmed by the round-2 review.
