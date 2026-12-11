---
round: 2
ledger:
    - key: loom-resume-parked-driver-unservable
      rounds:
        - 1
      status: resolved
    - key: broker-sender-placement-reads-all-reed-json
      rounds:
        - 1
      status: resolved
    - key: loom-driver-unarmed-no-bootstrap-lock
      rounds:
        - 1
      status: resolved
    - key: card1-grows-ratcheted-lifecycle-file
      rounds:
        - 1
      status: resolved
    - key: card10-test-stand-ins
      rounds:
        - 1
      status: resolved
    - key: tenter-guard-misses-gated-runners
      rounds:
        - 1
      status: resolved
    - key: webster-run-skips-fabric-sync
      rounds:
        - 1
      status: resolved
    - key: orch-run-wide-end-no-core-rule
      rounds:
        - 1
      status: resolved
    - key: replay-held-refuses-unbound-strands
      rounds:
        - 1
      status: resolved
    - key: place-refuses-over-stale-record
      rounds:
        - 1
      status: resolved
    - key: record-pane-mode-two-kill-sites
      rounds:
        - 1
      status: resolved
    - key: end-of-unbound-strand-refused-unlicensed
      rounds:
        - 1
      status: resolved
    - key: card8-two-tiers-no-files
      rounds:
        - 1
      status: resolved
    - key: overview-departures-not-in-decision-record
      rounds:
        - 1
      status: resolved
    - key: no-tenter-way-forward-offlinux-cause
      rounds:
        - 1
      status: resolved
    - key: card1-overclaims-record-bound-launch
      rounds:
        - 1
      status: resolved
    - key: overview-doc-misses-creel-restart
      rounds:
        - 1
      status: resolved
    - key: strand-go-headroom-cards-1-2
      rounds:
        - 1
      status: resolved
    - key: card10-helper-file-ratcheted-neighbour
      rounds:
        - 1
      status: resolved
    - key: broker-runs-shared-across-hubs
      rounds:
        - 1
      status: resolved
    - key: card7-facts-reads-reed-json-for-driver
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
    - key: card8-driver-resume-skip-restart-refusals
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 20 findings (5 BLOCKING). Round 2's review marks F1 through F20 resolved, so all twenty round-1 keys are carried as resolved.

Round 2 raised two new BLOCKING findings, both class consistency:

| ID | Key |
| --- | --- |
| F21 | card7-facts-reads-reed-json-for-driver |
| F22 | card8-driver-resume-skip-restart-refusals |

F21 comes from the round-1 fix for the loom-resume finding. Card 7's facts reads every worktree's reed.json to find the driver strand, which brings back the failure the plan had removed from card 4. F22 is that Card 8's brokered loom-driver and loom-resume skip the restart refusals that the real verbs run. No relabels were made.
