---
round: 4
ledger:
    - key: required-layer-matcher-cuts-list
      rounds:
        - 1
      status: resolved
    - key: hub-tests-fail-on-missing-layer
      rounds:
        - 1
      status: resolved
    - key: behaviour-docs-on-no-card
      rounds:
        - 1
      status: resolved
    - key: redundant-untented-typescript-row
      rounds:
        - 1
      status: resolved
    - key: false-sessionenv-precedent
      rounds:
        - 1
      status: resolved
    - key: new-code-near-file-length-cap
      rounds:
        - 1
      status: resolved
    - key: unreachable-outside-root-refusal
      rounds:
        - 1
      status: resolved
    - key: inadmissible-parse-rows
      rounds:
        - 1
      status: resolved
    - key: wrong-reason-policy-readers-valid
      rounds:
        - 1
      status: resolved
    - key: hand-written-tenter-refusal-in-test
      rounds:
        - 2
        - 3
        - 4
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 opened nine findings, mainly on tenter v0.16.0 under the shipped `required: true`; round 2 reported all nine resolved.

Round 2 raised F10: two test rows of card 3 hand-write tenter's refusal lines, against `PATTERN-test-stand-ins`.
The decision record gained the entry "Card 3's missing-layer rows inject an opaque error, not tenter's text" by round 3.
Card 3 was unchanged in rounds 3 and 4, although the finding text fixes the edit in full.
The class moved from `decision` to `consistency` with the ruling made.

Rounds 3 and 4 also report, outside their findings, that card 4 (`_lym/plan/04-tent-settings.md`) writes `internal/gateslot`'s config by hand in an `internal/tenting` test.
It has no ledger key because it is not a finding; the verdict passes it to the parent.
