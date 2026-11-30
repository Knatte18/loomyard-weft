---
round: 1
ledger:
  - key: held-deadline-passed-rule-pinned-only-by-race
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: held-client-timeout-from-release-no-upper-bound
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings, both on the held-call tests in `internal/githubclient/githubclient_test.go`.

- `held-deadline-passed-rule-pinned-only-by-race` (F1): folding the late-cancel subtest left the rule at `internal/githubclient/transport.go:84-88` caught only when a goroutine wins a race, against the claim that the fold pins the same rule.
  It is `design-wrong` because its fix replaces how the rule is tested, with a new subtest in a fake-clock bubble whose workability the finding marks unverified.
- `held-client-timeout-from-release-no-upper-bound` (F2): the client-timeout subtest bounds the sent deadline from below only.
  The finding text fixes the added check.
