---
round: 2
ledger:
    - key: d3-orch-config-row-raises-own-level
      rounds:
        - 1
      status: resolved
    - key: d3-queue-move-at-full-new-permission
      rounds:
        - 1
      status: resolved
    - key: d3-verdicts-cannot-drive-accept-sites
      rounds:
        - 1
      status: resolved
    - key: d8-no-due-trigger
      rounds:
        - 1
      status: resolved
    - key: d8-failed-chain-read-holds-note
      rounds:
        - 1
      status: resolved
    - key: d8-held-rule-keys-on-creation-time
      rounds:
        - 1
      status: resolved
    - key: d7-post-reaches-ancestor-orch
      rounds:
        - 1
      status: resolved
    - key: d9-held-covered-notes-no-owner
      rounds:
        - 1
      status: resolved
    - key: d2-migration-misses-local-and-profiles
      rounds:
        - 1
      status: resolved
    - key: d6-triage-types-list-encoding
      rounds:
        - 1
      status: resolved
    - key: d3-unread-level-fails-open-clean-accept
      rounds:
        - 1
      status: resolved
    - key: parent-design-at-halts-run-level-calls
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: parent-full-motif-task-from-note
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: d6-type-labels-leak-into-module-labels
      rounds:
        - 1
      status: resolved
    - key: halts-wording-vs-sketch-promotion
      rounds:
        - 1
      status: resolved
    - key: d8-immediate-bound-misstates-tick-wait
      rounds:
        - 1
      status: resolved
    - key: d2-mail-count-in-criterion
      rounds:
        - 1
      status: resolved
    - key: untiered-acceptance-checks
      rounds:
        - 1
      status: resolved
    - key: d10-rationale-miscounts-terms
      rounds:
        - 1
      status: resolved
    - key: d3-clean-round-past-budget-two-verdicts
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d3-profile-and-project-raise-level
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d5-renderer-names-config-keys-in-leaf-package
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d2-rename-misses-boolean-values
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 2 resolved seventeen of round 1's findings, the whole D3 table, D7, D8, D9 and D6 defect set among them.
The two `decision` findings, answered by the parent's added entries, came back as `consistency` carries F24 and F25.
The body still holds the unsplit motif row and the settled Open risks bullets.
Both fixes are local text edits that the review spells out.

Four new BLOCKING `design` findings come from round 1's own fixes.
F20 is a clean round past its spent budget matching two D3 accept rows.
F21 is a profile or a project letting the orch raise a level.
F22 is the stopclass renderer naming config keys in a standard-library-only package.
F23 is D2's rename missing boolean values in the worktree, run_settings and local stores.
