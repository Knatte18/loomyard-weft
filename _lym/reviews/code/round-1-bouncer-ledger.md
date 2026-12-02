---
round: 1
ledger:
    - key: retro-bypasses-intake-guard
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: shuttle-standins-above-shuttleengine
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: handwritten-github-answers
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: typelabel-note-refusal-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: addentry-outsider-mark-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: stencil-drops-starts-nothing
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: note-placement-fields-pass
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: strand-import-verdict-write-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stencil-static-prose-assertions
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: githubclient-doc-contradiction
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: board-skill-intake-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: orch-role-intake-fork-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised twelve findings, all open.
The gating ones are the retro board missing the intake guard wiring, the new shuttle stand-ins, the hand-written GitHub answers (a parent decision), and two untested guard branches.
The rest are stencil, doc and skill consistency items and two LOW test or guard gaps.
