---
round: 2
ledger:
    - key: chase-move-single-answer
      rounds:
        - 1
      status: resolved
    - key: stall-facts-move-reads-and-medians
      rounds:
        - 1
      status: resolved
    - key: first-pass-outcome-needs-side-effects
      rounds:
        - 1
      status: resolved
    - key: fast-lane-going-set
      rounds:
        - 1
      status: resolved
    - key: binary-restep-interleaved-reads
      rounds:
        - 1
      status: resolved
    - key: rule-facts-drop-read-short-cuts
      rounds:
        - 1
      status: resolved
    - key: predrive-pause-tests-checks-lost
      rounds:
        - 1
      status: resolved
    - key: wiring-cases-missing-catchup-hubslots
      rounds:
        - 1
      status: resolved
    - key: file-length-ratchet-not-lowered
      rounds:
        - 1
      status: resolved
    - key: loop-flow-other-ticks-fresh-start
      rounds:
        - 1
      status: resolved
    - key: loop-lock-hold-guard-dropped
      rounds:
        - 1
      status: resolved
    - key: loop-step6-duplicates-subtests
      rounds:
        - 1
      status: resolved
    - key: deleted-test-comment-citations
      rounds:
        - 1
      status: resolved
    - key: kept-wired-tier0-departs-d3
      rounds:
        - 1
      status: resolved
    - key: dobby-rig-move-list-incomplete
      rounds:
        - 1
      status: resolved
    - key: batten-arm-card-code-claims
      rounds:
        - 1
      status: resolved
    - key: batten-rig-callers-and-test-file
      rounds:
        - 1
      status: resolved
    - key: backoff-reset-condition
      rounds:
        - 1
      status: resolved
    - key: deleted-tests-accounted-by-function-not-row
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: battencli-one-rig-criterion-uncarried
      rounds:
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
---
**Round 1** opened 18 findings (9 BLOCKING, 6 MEDIUM, 3 LOW). Round 2's review reports all of them resolved, including the wired tier0 ruling, which an added decision-record entry settles.

**Round 2** opened two BLOCKING findings:

- **Row-by-row accounting.** Cards 13, 14 and 17 name a rule function or case as the taker of a deleted test, so rows are lost. This is the same kind of coverage gap round 1 found in card 14, on different rows.
- **One-rig criterion.** battencli's D2 bar on harness and fake types outside its rigs has no card.

**Seen but not raised** by the reviewer:

- Card 16 may remove the board seeding of entry `b` that a later subtest needs (unverified).
- Card 2's account of `overrunFallback` differs from `daemon.overrunBound`.
- Card 14 drops the check that no refusal is marked transient.

**Not yet judged:** card 21's flow steps.
