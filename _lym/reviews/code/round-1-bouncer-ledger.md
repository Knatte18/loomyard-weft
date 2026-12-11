---
round: 1
ledger:
    - key: npx-cached-package-still-runs
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: docs-overstate-npx-refusal
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: gate-config-failure-drops-pane-env
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: session-settings-reach-overstated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: pane-env-warn-names-env-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 (F1 to F5, in ledger order).

The main open question is the guard itself: `npm_config_yes=false` stops a download but not a package already in npx's cache, so the reported incident can recur.
The wording about what the setting does (second key) follows from how that is settled.

Reading the gate config in `sessionEnv` also made pane variables and rename checks depend on it loading.
The last key may need no change if that failure stops reaching the pane-env warning.
