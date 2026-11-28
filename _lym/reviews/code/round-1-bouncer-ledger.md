---
round: 1
ledger:
  - key: deleted-friction-note-accepted-as-kept
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: friction-mixed-and-no-base-cases-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: accept-audit-refusal-omits-kept-note
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: hub-geometry-frictiondir-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings on the handling of friction notes in webster's records-side audit.
The behaviour finding is that a deleted committed note counts as kept.
The others are missing test coverage (mixed set, no base, hub geometry), a refusal that does not name the kept note,
and a missing `Root-Cause:` trailer.
Each finding's text fixes its own result, so all are marked `mechanical`.
