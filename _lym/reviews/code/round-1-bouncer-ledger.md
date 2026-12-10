---
round: 1
ledger:
  - key: session-scope-cuts-reach-opened-sessions
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: worktree-keys-test-comment-overstates-invariant
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: settings-header-stale-agent-deny
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: docs-lag-session-scope-agent-keys
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

This is round 1, so there is no prior ledger.

The one open question of substance is F1: the session-scope cuts (`includeGitInstructions` false, plus the `Agent(<type>)` denies) also reach opened non-orch hub sessions, such as the board session. The goal names run sessions only. The parent either accepts this in a ruling or narrows the cuts through `resolveSessionScope`.

The other three findings are wording drift in comments and docs:
- F2: the test comment in `settings_test.go`.
- F3: the header of `settings.go`.
- F4: `doc.go`, `docs/overview.md` and `scope.go:145`.

Each has an exact fix in the review text.
