---
round: 2
ledger:
    - key: zero-keepwarm-cap-removes-slot-wait
      rounds: [1]
      status: resolved
    - key: run-plan-gates-keep-one-minute-wait
      rounds: [1]
      status: resolved
    - key: one-counts-source-for-four-counts
      rounds: [1, 2]
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: older-landing-printed-as-newest
      rounds: [1]
      status: resolved
    - key: parent-cost-fallback-not-comparable
      rounds: [1]
      status: resolved
    - key: validate-plan-stencils-name-no-timeout
      rounds: [1]
      status: resolved
    - key: merge-danger-understated
      rounds: [1]
      status: resolved
    - key: join-parts-slot-wait-per-part
      rounds: [1]
      status: resolved
    - key: empty-type-load-silent
      rounds: [1]
      status: resolved
    - key: mixed-rise-finding-contradicts-itself
      rounds: [1]
      status: resolved
    - key: gate-test-help-misstates-target-tiers
      rounds: [1]
      status: resolved
    - key: package-doc-missing-new-baseline-keys
      rounds: [1]
      status: resolved
    - key: self-check-text-skips-passing-envelope-findings
      rounds: [1]
      status: resolved
    - key: landing-cpu-time-unrounded
      rounds: [1]
      status: resolved
---
# Cross-round narrative

Round 1 raised 14 findings in three groups: the reach and behavior of the longer slot wait, what the cost finding claims, and texts beside the change.

Round 2 found all of them fixed but one path of the shared counts source.
Sources are now kept per count, but a count with no source of its own still falls back to the landing that last lowered any count.
That affects every baseline recorded before this change.
The fallback came from the first round's own fix text.
The round 2 fix text names the line to delete and the texts to correct with it.
