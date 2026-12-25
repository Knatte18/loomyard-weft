---
round: 1
ledger:
  - key: settlement-row-omits-unsetting-autonomy
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: inherit-unreadable-level-wrong-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: rerecorded-session-not-started-failed-cap
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: beam-create-help-omits-inherited-autonomy
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the review approved the diff and filed four findings, none gating.

- F1: the `ActionSetAutonomy` settlement row (`internal/stopclass/actions.go`, rendered in `docs/overview.md`) names only setting `beam.autonomy`, not unsetting it.
- F2: `InheritAutonomy` (`internal/hubgeom/autonomyset.go`) advises the failing command again when the level above does not read.
- F3: the re-recorded `session-not-started.json` tmux recording holds a failed cap-memory answer.
- F4: the help of `lym beam create` does not say that a new beam inherits the autonomy level.
