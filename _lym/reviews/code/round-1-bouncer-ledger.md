---
round: 1
ledger:
  - key: wake-hold-delays-refused-push
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: repeated-sleeps-postpone-summary-unbounded
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: retried-hand-on-still-mails-held-turn-notice
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: future-ended-sleep-counts-as-recent-wake
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: unreadable-threshold-warning-speaks-for-pusher
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: threshold-comments-miss-wake-meaning
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: state-sleeps-comment-outdated-purpose
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (first round, no prior ledger): 7 findings, all open.

- The wake hold on the push summary (`internal/dobbyengine/pushsummary.go`) goes too far in two ways: it also delays a refused push, which is the one gating finding, and repeated sleeps can postpone the summary without limit.
- The relay can still mail a held-turn notice ahead of a question whose hand-on is being retried.
- `WokeWithin` counts a sleep that ends after `now` as recent.
- The rest is wording: a warning in `pushTimingOf` that speaks for the pusher, and outdated comments on the push threshold and on `State.Sleeps`.
