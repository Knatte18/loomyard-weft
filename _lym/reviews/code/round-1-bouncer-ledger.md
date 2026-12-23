---
round: 1
ledger:
    - key: archive-tag-push-unchecked-on-discard
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: push-refusal-config-key-name
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: secret-file-stops-handover
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: refusal-under-hub-pause-leaves-run-unpaused
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: handover-parent-tag-unchecked
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: design-wrong
    - key: retry-sends-stale-checked-tip
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: failed-pause-notice-repeats
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: owner-machine-background-never-paused
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: push-help-omits-secret-refusal
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: description-omits-unrun-changed-test
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: plain-git-push-gap-awaits-parent
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
---
Round 1 is the first round: 11 findings, all open.

The review finds the check sound on the push paths it covers and finds the gaps at the edges. Two archive-tag flows push unchecked, one of them on cancel of a refused run. The owner archive of a hand-over fails on a secret file instead of leaving the tip out, and the parent tip's tag there is unchecked. A refusal under a hub pause adds no pause of the run. The rest are a retry that resends the first checked tip, a repeated notice, and wording in help, background and change description.

The open question of an agent's own `git push` needs a ruling from the run's parent.
