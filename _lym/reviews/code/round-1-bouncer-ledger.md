---
round: 1
ledger:
  - key: taken-reading-and-prompttaken-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: already-live-condition-dropped
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: draft-stuck-line-never-restarted
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: restart-success-leaves-failure-episode-open
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: overview-omits-restart
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: restart-cap-line-repeats
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: restart-doc-comment-not-self-contained
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised seven findings, all open. The one gating item is the missing tests for the taken reading and for `Runner.PromptTaken`.

The already-live condition is a question for the run's parent: the review's fix leaves the code in place until the parent rules whether the Goal covers every started agent.

The draft case changes what the reading's `Idle` field means, so its fix needs a fresh review. The rest are local corrections.
