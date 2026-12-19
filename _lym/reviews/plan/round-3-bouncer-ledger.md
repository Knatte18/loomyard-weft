---
round: 3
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
    rounds: [2, 3]
    status: open
    class: decision
    severity: BLOCKING
    fix: mechanical
---

Round 1 opened nine findings, mainly on tenter v0.16.0 under the shipped `required: true`; round 2 reported all nine resolved.

Round 2 raised F10: two test rows of card 3 hand-write tenter's refusal lines, against `PATTERN-test-stand-ins`.
It needed a ruling.
By round 3 the decision record carries the entry "Card 3's missing-layer rows inject an opaque error, not tenter's text", but card 3 is unchanged.
The finding text now fixes the edit in full, so the fix is marked `mechanical`.

Round 3 also reports, outside its findings, that card 4 (`_lym/plan/04-tent-settings.md:78`) writes `internal/gateslot`'s config by hand in an `internal/tenting` test.
It has no ledger key because it is not a finding; the round 3 verdict passes it to the parent.
