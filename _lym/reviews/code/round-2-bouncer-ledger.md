---
round: 2
ledger:
    - key: host-wait-uncapped-for-agent-calls
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: pushnow-attempt-marks-no-milestone
      rounds:
        - 1
      status: resolved
    - key: host-wait-sleeps-inside-inflight-mark
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: corrupt-hostwait-record-never-heals
      rounds:
        - 1
      status: resolved
    - key: no-test-for-startmilestone-seam
      rounds:
        - 1
      status: resolved
    - key: blast-radius-names-only-pushes
      rounds:
        - 1
      status: resolved
    - key: gitexec-host-gate-untested
      rounds:
        - 1
      status: resolved
    - key: wait-test-expectations-use-own-constants
      rounds:
        - 1
      status: resolved
    - key: started-taken-after-wait-read
      rounds:
        - 1
      status: resolved
    - key: dash-u-read-as-value-option
      rounds:
        - 1
      status: resolved
    - key: failed-milestone-mark-starts-no-pusher
      rounds:
        - 1
      status: resolved
    - key: pushurl-and-insteadof-ignored
      rounds:
        - 1
      status: resolved
    - key: template-comments-describe-old-timing
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: round-window-help-lost-antecedent
      rounds:
        - 1
      status: resolved
    - key: daemon-wakeups-max-age-basis
      rounds:
        - 1
      status: resolved
---
Round 2 maps F1 to host-wait-uncapped-for-agent-calls, F2 to host-wait-sleeps-inside-inflight-mark and F3 to template-comments-describe-old-timing.
F1 is narrowed to the strand process whose cwd or worktree does not resolve.
F2 is narrowed to the host wait re-read after a pause hold, which runs under the in-flight marker and with a fresh cap.
F3 is the push ceiling comments dropping the driver's network re-step wait.
Every other round-1 key is resolved.
