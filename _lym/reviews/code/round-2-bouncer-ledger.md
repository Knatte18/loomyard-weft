---
round: 2
ledger:
  - key: narrow-engine-test-of-bolt-squash-switch
    rounds: [1]
    status: resolved
  - key: loosened-check-trailers-missing
    rounds: [1]
    status: resolved
  - key: squash-drops-history-reports-read
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: closing-pull-failure-names-no-way-forward
    rounds: [1]
    status: resolved
  - key: squash-outcome-lost-on-state-write-failure
    rounds: [1]
    status: resolved
  - key: dobby-outcome-comments-contradict-verb
    rounds: [1]
    status: resolved
  - key: bolt-squash-background-false-divergence-refusal
    rounds: [1]
    status: resolved
  - key: folded-read-tip-has-no-replay-twin
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: expiry-assertion-excuses-any-ref
    rounds: [1]
    status: resolved
  - key: outcome-day-comment-names-wrong-day
    rounds: [1]
    status: resolved
  - key: fabric-boundary-background-expiry-wording
    rounds: [1]
    status: resolved
---
Round 1 raised eleven findings: one BLOCKING, two MEDIUM, six LOW and two NIT.
The BLOCKING one was a narrow engine test of the squash switch key, which PATTERN-fabric-core forbids.

Round 2 reports nine of them resolved and two still open, both now documentation only.
The loss of board history that `lym report` reads is accepted on record by an arbiter ruling; what remains is stating that limit in docs/overview.md, internal/reportengine/doc.go and the comment of ComputeRaddle.
The missing replay twin for a folded read tip keeps the ordinary replay, as ruled; what remains is saying so in the doc comment of Bolt.Squash.
No new finding was raised in round 2.
