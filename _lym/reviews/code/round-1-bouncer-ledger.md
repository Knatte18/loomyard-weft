---
round: 1
ledger:
    - key: renewal-runs-inside-tent
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: tented-waiter-has-no-renewal-route
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: refused-resume-changes-untented-sessions
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: load-turn-auth-failure-unhandled
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: orch-auth-failure-unhandled
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: again-compare-refuses-operator-login
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: no-retry-cadence-after-failed-renewal
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: login-watch-lost-on-reattach
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
---
Round 1 opened eight findings on the handling of a tented session's failed login.

- Where the renewal runs: it runs in the process that waits on the run, which may itself be tented.
  Whether runs with a tented waiter get a renewal route at all is a choice the review leaves to the run's parent.
- Paths the handling does not reach: a failed login during a tented start, and the orch session.
- Reach beyond the intended set: the `refusedResume` change also alters untented sessions.
- State across repeated failures: the repeated-failure token comparison, the missing retry cadence and the in-memory login watch.
