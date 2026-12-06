---
round: 2
ledger:
    - key: strand-starting-roles-narrow-and-lose-tmux-socket
      rounds:
        - 1
      status: resolved
    - key: session-pane-line-names-lym-by-bare-name
      rounds:
        - 1
      status: resolved
    - key: narrowed-session-keeps-write-on-area-temp-root
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: creel-daemon-spawned-from-narrowed-session
      rounds:
        - 1
      status: resolved
    - key: strand-stored-without-wrap-resumes-unnarrowed
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: prime-sessions-keep-whole-hub-domain
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: whole-bolt-checkout-granted-with-write
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: in-area-session-comment-claims-doubt-wrapped-line-starts
      rounds:
        - 1
      status: resolved
    - key: failed-provider-wait-reported-as-attach-client
      rounds:
        - 1
      status: resolved
    - key: narrowing-test-could-be-subtest-of-restriction-test
      rounds:
        - 1
      status: resolved
    - key: outside-area-session-test-could-be-rows-of-areacli-test
      rounds:
        - 1
      status: resolved
    - key: area-root-env-constant-duplicates-tmux-tempdir-env
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 findings F1 to F11 map in order to the first eleven keys.
Round 2 resolved the strand-starting roles, the bare `lym` pane line, the creel daemon spawn and the four LOW findings.
Four design MEDIUM keys carry into round 2 as F13 (temp directory), F14 (unwrapped strand resume), F15 (prime sessions) and F16 (Bolt checkout write); each offers two choices and needs a fresh review of its new text.
The new BLOCKING key is F12, a duplicate constant the F3 fix added, fixed by reusing `tmuxTempDirEnv`.
