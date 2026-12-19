---
round: 2
ledger:
    - key: no-line-budget-for-d1-goal
      rounds:
        - 1
      status: resolved
    - key: card8-moved-posix-steps-lack-windows-skip
      rounds:
        - 1
      status: resolved
    - key: card1-rig-leaves-helpers-outside
      rounds:
        - 1
      status: resolved
    - key: cost-report-keeps-two-compute-tests
      rounds:
        - 1
      status: resolved
    - key: convergence-report-keeps-many-compute-tests
      rounds:
        - 1
      status: resolved
    - key: card11-keeps-wording-pin-d5-names
      rounds:
        - 1
      status: resolved
    - key: test-count-figures-miss-run-calls
      rounds:
        - 1
      status: resolved
    - key: cards-11-14-missing-after
      rounds:
        - 1
      status: resolved
    - key: card2-computed-path-empty-share-unstated
      rounds:
        - 1
      status: resolved
    - key: card5-boundary-field-cannot-carry-replace
      rounds:
        - 1
      status: resolved
    - key: card10-leaves-farmlink-file-with-one-helper
      rounds:
        - 1
      status: resolved
    - key: card7-kept-cross-package-case-emptied
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1: eleven findings, none BLOCKING, six MEDIUM, five LOW.
Round 2: all eleven resolved. The two decision findings were settled by added decision-record entries (one Compute table test; keep the gateLoadRefusal way-forward test).

One new BLOCKING finding (F12): card 7 removes the two `TestGateRedFirst` cases that alone write `calc/calc_test.go`, so the kept cross-package case passes without checking the per-package split that card 11 relies on it to cover. The review says this predates round 1's fixes and was not run to confirm the proposed fix.

Noted by the round 2 review below BLOCKING, for the parent, with no ledger key:
D4 fold-or-cut judgments missing for several tests and existing flows; three tests stay top-level tier1 while the overview records two departures;
card 3 removes the only step found printing `narrowedLine`, card 10 the only scripted row asserting a local-rerun shortage reaches `runEnd.shortage`;
card 8's ImpactSummary says ten flow steps where its Intent lists nine; card 12's claim that `fake_test.go` holds every run builder misses `tapestryRun` and `stopRun`.
