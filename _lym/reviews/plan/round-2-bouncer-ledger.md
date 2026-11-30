---
round: 2
ledger:
    - key: judge-shape-unlicensed-against-phased-snapshots
      rounds:
        - 1
      status: resolved
    - key: card6-strands-shared-board-test-helpers
      rounds:
        - 1
      status: resolved
    - key: card6-moves-fabric-one-repository-test-to-board
      rounds:
        - 1
      status: resolved
    - key: takeover-fixture-nil-statusfile
      rounds:
        - 1
      status: resolved
    - key: printed-mutations-test-missing-bolt-and-set-aside
      rounds:
        - 1
      status: resolved
    - key: boltpullnext-no-answer-for-ordinary-replay-error
      rounds:
        - 1
      status: resolved
    - key: filerevision-not-found-branch-untested
      rounds:
        - 1
      status: resolved
    - key: combined-board-weft-set-aside-row-unreachable
      rounds:
        - 1
      status: resolved
    - key: weft-rows-hand-written-shed-status
      rounds:
        - 1
      status: resolved
    - key: worktree-seam-rewrite-drops-heddle-assertion
      rounds:
        - 1
      status: resolved
    - key: endedset-rows-duplicate-tier0-rules
      rounds:
        - 1
      status: resolved
    - key: seam-refusal-row-cannot-show-no-fetch
      rounds:
        - 1
      status: resolved
    - key: stencilcommit-file-comment-no-target
      rounds:
        - 1
      status: resolved
    - key: card4-impactsummary-misses-anchor-caller
      rounds:
        - 1
      status: resolved
    - key: card8-missing-boltreplaybyentry-target
      rounds:
        - 1
      status: resolved
    - key: replay-flow-failed-read-after-pick-skips-restore
      rounds:
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: pull-flow-fetches-before-early-weft-stops
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: reconcile-sweep-scans-junctions-before-wiring
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1's keys are all resolved by the latest review.
Its main one, the rule shape for every moved verb, was settled by the decision record's added entry 'Plan keeps D2 and D3 rule shape for every verb'.

Round 2 opens three keys, all on flows recast under that ruling:
the new phased shape changes when today's reads happen relative to actions, fetches and early stops, or what happens when a read fails.
