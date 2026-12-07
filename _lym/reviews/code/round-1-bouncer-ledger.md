---
round: 1
ledger:
    - key: launch-moves-lym-state-without-lym-state-home
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: open-session-exports-state-home-into-pane-shell
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: tmuxkit-clearing-lym-state-home-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: supervisor-lym-state-home-wiring-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: claude-state-name-copies-untied
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: test-isolation-background-omits-clearing
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: gate-farm-doc-old-state-base-order
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: write-grant-dir-world-readable
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: standalonegeom-doc-omits-lym-state-home
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised its findings around one change: the Claude launch in an area exports its own `XDG_STATE_HOME`, and lym reads `LYM_STATE_HOME` first.
The gating ones are the launch in an area that lacks `LYM_STATE_HOME`, and the two untested guards (test kit clearing, supervisor wiring).
The rest are the pane-shell export, directory mode, an untied directory name and stale docs.
