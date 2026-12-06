---
round: 1
ledger:
  - key: strand-starting-roles-narrow-and-lose-tmux-socket
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: session-pane-line-names-lym-by-bare-name
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: narrowed-session-keeps-write-on-area-temp-root
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: creel-daemon-spawned-from-narrowed-session
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: strand-stored-without-wrap-resumes-unnarrowed
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: prime-sessions-keep-whole-hub-domain
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: whole-bolt-checkout-granted-with-write
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: in-area-session-comment-claims-doubt-wrapped-line-starts
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: failed-provider-wait-reported-as-attach-client
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: narrowing-test-could-be-subtest-of-restriction-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: outside-area-session-test-could-be-rows-of-areacli-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger exists to carry forward.
Keys map to the review's findings in order: F1 to F11.
The two BLOCKING keys are the strand-starting roles that lose the tmux socket and the bare `lym` in the pane line.
The two MEDIUM design keys are the area temp root's write grant and the creel daemon spawned from a narrowed session.
The three MEDIUM decision keys are the author's choice between two sound fixes each.
The four LOW keys are local corrections.
