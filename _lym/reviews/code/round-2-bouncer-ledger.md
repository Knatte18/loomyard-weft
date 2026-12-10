---
round: 2
ledger:
  - key: operator-launch-tenter-drops-claude-config-dir
    rounds: [1]
    status: resolved
  - key: local-layer-can-switch-tenting-off
    rounds: [1]
    status: resolved
  - key: gate-no-network-unenforced-undocumented
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gatecli-doc-process-tag-kill-stale
    rounds: [1]
    status: resolved
  - key: summary-misplaces-session-tenter-policy
    rounds: [1]
    status: resolved
  - key: runner-doc-comment-lines-dropped
    rounds: [1]
    status: resolved
  - key: off-linux-warning-wrong-cause
    rounds: [1]
    status: resolved
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: resolved
  - key: red-first-warns-as-gate-test
    rounds: [1]
    status: resolved
---
Round 1 opened nine keys, one of them BLOCKING (`operator-launch-tenter-drops-claude-config-dir`).

Round 2 reports eight of them resolved.
The operator launch now sets its environment inside the confinement, and `TestConfinement_Argv` pins the argument list.
The local-layer switch stays open both ways per layer by the parent's ruling, and the change description says so.

One key remains: `gate-no-network-unenforced-undocumented`.
The rulings settle that lym does not check the gate policy's network setting, and that three texts must say the policy must allow no network:
the Confinement section of `internal/gatecli/doc.go`, the `shuttle.tenting` comment in `internal/shuttleengine/template.yaml` and the gate bullet of `docs/overview.md`.
Round 2 found none of the three saying it.
The finding spells out the exact sentence for each place, so the fix is now `mechanical`.
Its class moved from `decision` to `design`: the choice is made, and what is left is that the ruled change is missing.
