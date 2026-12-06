---
round: 2
ledger:
    - key: reroute-loses-reply-hold-chase-knockoff
      rounds:
        - 1
      status: resolved
    - key: reroute-bound-stuck-module
      rounds:
        - 1
      status: resolved
    - key: answerer-relay-carries-lym-authority
      rounds:
        - 1
      status: resolved
    - key: pattern-autonomy-module-false-and-untested
      rounds:
        - 1
      status: resolved
    - key: reroute-slug-source-and-bare-notices
      rounds:
        - 1
      status: resolved
    - key: hold-notice-not-signed-as-module
      rounds:
        - 1
      status: resolved
    - key: relay-gone-or-moved-asker
      rounds:
        - 1
      status: resolved
    - key: forward-drops-topic-run-tags
      rounds:
        - 1
      status: resolved
    - key: quoted-original-carries-level-stamp
      rounds:
        - 1
      status: resolved
    - key: orch-seam-err-no-orch-strand-contract
      rounds:
        - 1
      status: resolved
    - key: d8-flipped-rows-text-and-sweep-row
      rounds:
        - 1
      status: resolved
    - key: pattern-autonomy-table-renders-claim
      rounds:
        - 1
      status: resolved
    - key: autonomy-route-unread-column-reason
      rounds:
        - 1
      status: resolved
    - key: d8-cycle-check-transitive
      rounds:
        - 1
      status: resolved
    - key: d6-landed-source
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: LOW
      fix: design-wrong
    - key: open-risk-repeats-settled-assumption
      rounds:
        - 1
      status: resolved
    - key: stopclass-acceptance-no-tier
      rounds:
        - 1
      status: resolved
    - key: d3-rerouted-forward-never-settles
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1's BLOCKING and design keys are resolved by the round-2 prior list.
Round 2 raised F18 as `d3-rerouted-forward-never-settles`: D3's settle depends on a knock-off line that never reaches the module at `halts`, or at `full` with the slack button on.
F19 carries F15 as `d6-landed-source`: the run status D6 reads is cleared by the dobby's done-run clear, so the fix needs a source that outlives it.
