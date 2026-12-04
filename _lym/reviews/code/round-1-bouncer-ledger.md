---
round: 1
ledger:
    - key: leaser-test-rewrites-farmlisten-state-record
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: first-dial-grace-margin-doc
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: merge-danger-door-for-started-key
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened every key.
The blocking one is a new `gatecli` leaser test that hand-writes the farm listener's state record, against `PATTERN-test-stand-ins`;
the review's proposed correction is a clock seam on the leaser, so the test reads the real record at a later time.
The others are the `FirstDialGrace` doc comment, which misdescribes what its margin covers,
and the change description's merge door, called `two-way` while the diff adds a key to the listener's state record.
