---
round: 1
ledger:
    - key: code-runs-inherit-git-shim
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: creel-daemon-upkeep-at-shim
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: on-to-shim-restart-stops-before-host-git-check
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: boolean-spellings-refused-by-tenting-switch
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: rule-documents-tie-shim-to-tent
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: overview-and-gui-spec-describe-old-switch
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: go-comments-state-old-tenting-states
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened eight findings, all about the new `shim` value of the tenting switch.

The main one is that code lym runs from a shim session (gate tiers, build steps, card verify lines, drift steps, the dev deploy) inherits the git shim on PATH and its three variables.
The review left some of the affected runs unverified.

Three other behaviour gaps are open: creel's daemon is kept up only at `on`; a switch from `on` to `shim` stops the session before the host git check can refuse; and boolean spellings such as `on` and `off` no longer load.

The rest are stale or understated text: the PATTERN documents, the overview and GUI spec, the Merge danger section and several Go comments.
