---
round: 2
ledger:
  - key: required-layer-matcher-cuts-list
    rounds: [1]
    status: resolved
  - key: hub-tests-fail-on-missing-layer
    rounds: [1]
    status: resolved
  - key: behaviour-docs-on-no-card
    rounds: [1]
    status: resolved
  - key: redundant-untented-typescript-row
    rounds: [1]
    status: resolved
  - key: false-sessionenv-precedent
    rounds: [1]
    status: resolved
  - key: new-code-near-file-length-cap
    rounds: [1]
    status: resolved
  - key: unreachable-outside-root-refusal
    rounds: [1]
    status: resolved
  - key: inadmissible-parse-rows
    rounds: [1]
    status: resolved
  - key: wrong-reason-policy-readers-valid
    rounds: [1]
    status: resolved
  - key: hand-written-tenter-refusal-in-test
    rounds: [2]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
---

Round 1 opened nine findings, mainly on tenter v0.16.0 under the shipped `required: true`: a required-layer matcher that cut the layer list at a `;`, and hub tests that failed rather than skipped on a machine missing a layer.
Round 2 reports all nine resolved.

Round 2 raises one new finding (F10) on a changed hunk of card 3: two test rows hand-write tenter's refusal lines, which `PATTERN-test-stand-ins` forbids.
It needs a ruling from the parent: accept the gap with a record, or take the lines from a real recording, whose feasibility is unverified.
