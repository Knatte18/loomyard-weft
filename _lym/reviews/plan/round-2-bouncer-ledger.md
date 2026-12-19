---
round: 2
ledger:
    - key: card2-ending-helpers-resigned-without-callers
      rounds:
        - 1
      status: resolved
    - key: flow-tests-have-no-flow-file
      rounds:
        - 1
      status: resolved
    - key: gitrepo-retry-flow-cannot-reach-sleep-seam
      rounds:
        - 1
      status: resolved
    - key: anchorfake-benign-seams-break-kept-rows
      rounds:
        - 1
      status: resolved
    - key: alive-lock-store-deleted-under-kept-tests
      rounds:
        - 1
      status: resolved
    - key: removerequest-misses-remover-run-choices
      rounds:
        - 1
      status: resolved
    - key: landing-queue-mark-shapes-folded-into-one-step
      rounds:
        - 1
      status: resolved
    - key: pattern-backgrounds-name-deleted-tests
      rounds:
        - 1
      status: resolved
    - key: gitrepo-cards-overlap-7fb00112a
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: deletion-accounting-left-to-run-time
      rounds:
        - 1
      status: resolved
    - key: redundancy-report-run-twice
      rounds:
        - 1
      status: resolved
    - key: card11-early-return-placement
      rounds:
        - 1
      status: resolved
    - key: card8-taskhead-cites-unreached-calls
      rounds:
        - 1
      status: resolved
    - key: followup-comment-names-deleted-testreadrun
      rounds:
        - 1
      status: resolved
    - key: core-cannot-reach-names-in-moved-texts
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 14 findings; round 2 reports 13 of them resolved, two through the parent's added entries (deletion accounting at run time, no second redundancy run).

Still open from round 1: the gitrepo overlap with commit 7fb00112a. Card 23 has the kept push tests change builder calls, and the commit rewrites one of those lines. The proposed fix moves the builders to the rig and binds their old names, which changes the overview decision's wording.

New in round 2: the stdlib-only core cannot reach the names its moved texts carry (halt kinds, reason prefixes, config and beam keys, other packages' constants), so cards 2, 4, 5 and 6 would repeat them as literals. The proposed fix passes them in as facts and changes the staged-facts decision.

The round-2 review also lists points it did not raise as findings; they are not ledger entries.
