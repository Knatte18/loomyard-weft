---
round: 1
ledger:
    - key: operator-launch-tenter-drops-claude-config-dir
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: local-layer-can-switch-tenting-off
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: gate-no-network-unenforced-undocumented
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: gatecli-doc-process-tag-kill-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-misplaces-session-tenter-policy
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: runner-doc-comment-lines-dropped
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: off-linux-warning-wrong-cause
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: summary-blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: red-first-warns-as-gate-test
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened nine keys.

The one that gates is `operator-launch-tenter-drops-claude-config-dir`.
When `lym claude` runs under tenter, `CLAUDE_CONFIG_DIR` goes into tenter's environment rather than the confined program's, so tenter's env policy drops it.
The proposed fix changes `Confinement.Argv` to take an env map and emit an `env -u/NAME=VALUE` prefix inside the confinement.
That is an interface change, so the fix needs a fresh review.

Two `decision` keys wait on the parent:
- whether a worktree's local layer may turn `shuttle.tenting` off;
- whether the gate's no-network rule is documented only, or checked by lym.

The `off-linux-warning-wrong-cause` key proposes a new exported `tenting.Absence`, so it is marked `design-wrong` even though it is LOW.

The rest are local text or doc corrections whose result the finding already spells out:
- the stale process-tag paragraph in the gatecli doc;
- the summary's policy location;
- the Runner comment lines;
- the blast radius;
- the red-first warning prefix.
