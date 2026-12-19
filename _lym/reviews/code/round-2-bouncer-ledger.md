---
round: 2
ledger:
  - key: pass-gate-narrowing-unaccepted
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: land-pull-ungated-unlisted
    rounds: [1]
    status: resolved
  - key: cancelled-held-fetch-misreported
    rounds: [1]
    status: resolved
  - key: host-probe-ignores-carried-gate
    rounds: [1]
    status: resolved
  - key: takeovers-handover-drops-context
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: pass-wiring-untested
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unrun-tierpurity-test-unnamed
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: roundtrip-body-not-closed-on-gate-error
    rounds: [1]
    status: resolved
  - key: remote-refs-lock-bullet-stale
    rounds: [1]
    status: resolved
  - key: tryholdpushround-doc-stale
    rounds: [1]
    status: resolved
  - key: overview-names-github-calls
    rounds: [1]
    status: resolved
---

Round 1 raised eleven findings; round 2 closed seven of those keys and raised no new one.

Four keys stay open:

- The narrowing of the pass gate: ruled on by arbiter-r1-ed4690, with the rest carried by board task `dobby-pass-gate-remaining-calls`, but no added entry closes the finding.
- The hand-over: the round-1 fix passed `Context` into a `RunPush` that `HandOver` never reads. The review offers either carrying the gate through `fabricengine`'s hand-over calls or correcting the change description.
- Pass wiring: the test narrowed the gap, but dropping the gate at the seams still fails no test. Now LOW.
- The unrun `cmd/lym` tier-purity test is still not named in the change description.
