---
round: 1
ledger:
  - key: statusline-help-omits-skipped-reading
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: accountkeeper-comments-only-session-usage
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: answeredsince-empty-transcript-path
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 opened three findings, none gating.

- `statusline-help-omits-skipped-reading` (F1): the `claude statusline` long help in internal/claudecli/cli.go does not name the session whose reading is left out.
- `accountkeeper-comments-only-session-usage` (F2): two comments in internal/shuttleengine/accountkeeper.go describe the stored usage as session-reported only.
- `answeredsince-empty-transcript-path` (F3): `answeredSince` in internal/shuttleengine/claudeengine/activity.go reads the relative `subagents` directory when the transcript path is empty.
