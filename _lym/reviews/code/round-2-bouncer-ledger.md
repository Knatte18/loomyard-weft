---
round: 2
ledger:
  - key: renewal-runs-inside-tent
    rounds: [1]
    status: resolved
  - key: tented-waiter-has-no-renewal-route
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: refused-resume-changes-untented-sessions
    rounds: [1]
    status: resolved
  - key: load-turn-auth-failure-unhandled
    rounds: [1]
    status: resolved
  - key: orch-auth-failure-unhandled
    rounds: [1]
    status: resolved
  - key: again-compare-refuses-operator-login
    rounds: [1]
    status: resolved
  - key: no-retry-cadence-after-failed-renewal
    rounds: [1]
    status: resolved
  - key: login-watch-lost-on-reattach
    rounds: [1]
    status: resolved
---
Round 1 opened eight findings on the handling of a tented session's failed login: where the renewal runs, the paths the handling does not reach, its reach into untented sessions, and its state across repeated failures.

Round 2 reports seven of them resolved.
The orch session gap is resolved by being recorded in the change description as left out.

One stays open.
A ruling accepts that a run waited on from inside a tent is never renewed, and asks for a Design decisions bullet in `_lym/landing/summary.md` saying so.
The round 2 review found no such bullet; what remains is that text, not a code change.
