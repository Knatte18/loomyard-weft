---
round: 1
ledger:
    - key: tmux-recordings-hand-edited
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: stored-pointer-stale-away-state
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unanswered-slack-message-takes-later-reply
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: away-verb-depends-on-relay
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unrun-file-length-test-not-named
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: old-slack-message-sets-away-again
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: slash-command-does-not-end-away
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: removed-beam-leaves-away-state
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: slack-stop-help-incomplete
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: stale-presence-path-comment
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: waitreminder-case-names-old-presence
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: restart-cap-reordered
      rounds:
        - 1
      status: open
      class: scope
      severity: NIT
      fix: mechanical
    - key: standin-inventory-names-presence-file
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: hookoutput-doc-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so nothing carries over and nothing is resolved.
The review finds the change builds what the answer key asks for.
It blocks on how the four tmux recordings were changed.
Its three gating design faults are a stored resume pointer that states an old away state, an unanswered Slack message that lets a later turn's reply go out, and the `away` verb refusing when the relay cannot start.
The two `decision` entries each offer a choice between accepting a gap and closing it.
