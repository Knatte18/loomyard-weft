---
round: 1
ledger:
    - key: chase-move-single-answer
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: stall-facts-move-reads-and-medians
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: first-pass-outcome-needs-side-effects
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: fast-lane-going-set
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: binary-restep-interleaved-reads
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: rule-facts-drop-read-short-cuts
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: predrive-pause-tests-checks-lost
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: wiring-cases-missing-catchup-hubslots
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: file-length-ratchet-not-lowered
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: loop-flow-other-ticks-fresh-start
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: loop-lock-hold-guard-dropped
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: loop-step6-duplicates-subtests
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: deleted-test-comment-citations
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: kept-wired-tier0-departs-d3
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: dobby-rig-move-list-incomplete
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: batten-arm-card-code-claims
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: batten-rig-callers-and-test-file
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: backoff-reset-condition
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened 18 findings: 9 BLOCKING, 6 MEDIUM and 3 LOW. All are open.

- **Main theme.** The rule-extraction cards (1 to 5, 12, 13, 18) move reads, side effects or effect-dependent choices ahead of a pure function, which would change behaviour.
- **Coverage losses.** Card 14 drops checks and wiring cases, and card 9 loses one fresh-start rule and a hold guard.
- **Smaller gaps.** These are the ratchet entries, comment citations, the rig move list and some wrong code claims.
- **Parent ruling.** `kept-wired-tier0-departs-d3` asks for one on whether a wired tier0 test may stay as a rule's only holder.
- **Not yet judged.** Card 16's narrowed flow files, the harness reach of the flow steps in cards 8, 14 and 21, and battenshed fakes beyond card 20's list.
